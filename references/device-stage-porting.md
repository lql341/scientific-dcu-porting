# Stage-by-stage device porting

Porting an existing CPU solver one stage at a time keeps a working oracle at every
step. The cost is that each stage needs its own seam, its own correctness check and
its own decision about whether the device actually wins. The sections below are the
failure modes that pattern hits, roughly in the order they bite.

## Audit before implementing

- **A device entry with no caller is unverified, not done.** Search for the call site.
  An entry written and never wired has never executed, so its transfer contract,
  bounds handling and pointer ownership are all untested — and some of those entries
  pass host addresses straight to a kernel, which aborts inside the driver rather
  than at launch. Treat "it exists in the backend class" as a claim to disprove.
- **Check loop bounds, not just arithmetic.** One thread walking the whole face or
  element array is `O(nParts²)`. It computes correct numbers slowly and presents as a
  performance problem instead of the design error it is. A correct kernel with the
  wrong complexity passes every small case.
- **Confirm the profiler maps the stage.** A stage with no category mapping has its
  cost attributed to a neighbour, so the largest term in the step can read as
  negligible. Measure per task before deciding what is worth porting; a stage that
  was written off as a few percent has turned out to be half the step.

## Preserve the accumulation order

Bit-exact agreement with the CPU oracle needs the same floating-point summation
order, not only the same formula. A scattered or reordered sum differs in the last
bits, and on near-zero cancellation that difference survives the whole solve.

- Enumerate a cell's neighbours in the order the host visits them. Building the
  cell-to-face list in one ascending pass over the face array gives that order for
  free; sorting the list or letting a hash decide breaks it.
- Use atomics only for quantities that are not compared. Operator coefficients
  (implicit spectral radii, off-diagonal matrices) tolerate reordering; residuals,
  face fluxes and reported fields do not.
- Extract the shared formula into a header compiled by both the host loop and the
  kernel, so the two cannot drift into separate transcriptions. The host source stays
  the reference and is cited by file and line.

## Serial dependence

Gauss-Seidel sweeps, in-place updates, and any cell reading a neighbour already
updated in the same pass cannot be parallelised over cells directly. Two options
keep the semantics:

- **Level schedule.** Compute each cell's distance from the sweep start over the same
  adjacency, launch one kernel per level in order, and run each level's cells
  together. Every dependency points at a strictly lower level, so the sequential
  read-after-write chain is reproduced exactly rather than approximated. Cost: `L`
  launches per sweep.
- **Colour / red-black ordering.** Collapses the levels to a small constant but
  changes the iteration, so the CPU oracle no longer predicts the device answer and
  the numerical gate must be re-derived.

Estimate before implementing. `L` grows with the mesh diameter — `L ≈ nx+ny+nz` for a
structured block — and per-level occupancy is `nCells / L`. A few hundred thousand
cells can give `L` in the hundreds with a few thousand cells per launch, at which
point launch overhead exceeds the parallel gain. Measure the sequential algorithm on
the host first and report a sublinear or slower result as a legitimate outcome; adding
launches does not recover it.

## Data movement

- **Every device entry owns a transfer contract**: upload each input plane, run,
  download each output plane the host reads next. A kernel handed a host address does
  not fail at launch — it aborts inside the driver on first touch, which reads as a
  device fault rather than a missing copy.
- **Cache only what the partition fixes** (adjacency, level schedules, geometry), keyed
  on source-array identity and extent. Never cache per-step arrays by pointer: solver
  fields keep a stable data pointer while their contents change, so a pointer-keyed
  cache serves stale data silently and produces residuals that look plausible.
- **Count what is actually re-sent.** Uploading connectivity, normals or mean-flow
  state the kernel never reads can cost more than the kernel, and it is invisible in
  the stage table because it hides inside an already-accepted entry.
- Keep the same formula for helper aliases of different element types. A
  `unique_ptr<Buffer<Real>>` alias handed an `int*` picks the wrong overload or fails
  to compile late; give integer planes their own helper.

## Timing and tolerance

- **Read the comparator, not the label.** A gate labelled `1e-12` may compute
  `|a-b| / max(1, |a|, |b|)`; when the compared quantity is of order `1e-6`, that gate
  is `1e-6` relative. Quote the expression, and record the true relative error next to
  the gate number.
- **Take a speedup from the two arms of one job.** Allocations differ; the same case
  can move several percent between them with both arms moving together, so a
  cross-allocation ratio measures the nodes rather than the port. Record which basis a
  number came from, or it stops being reproducible.
- **Check the timing harness for double counting.** A task dispatcher that records a
  duration both on dispatch and on completion doubles every task total; totals then
  exceed wall clock by the duplication factor, which is the symptom to look for before
  believing any ratio.
- **Track the binary, not the source tree.** A negative result from a binary built
  before the fix it was meant to test has cost whole rounds. Verify the revision or
  hash the job compiled into the binary before reasoning about its output.

## Reporting a partially ported chain

A stage-at-a-time port is complete only when every stage the case exercises has been
moved, measured and numbered. Until then:

- Report per-stage speedups and the end-to-end number separately; a fast stage does not
  imply a fast step when a serial stage dominates.
- State a slower stage as a measured finding with its cost model, not as an unfinished
  item, and say whether it is enabled, optional, or bypassed.
- Keep the CPU path callable for every stage, so a regression isolates to one seam
  instead of the whole chain.