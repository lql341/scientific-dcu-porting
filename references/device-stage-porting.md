# Stage-by-stage device porting

Porting an existing CPU code one stage at a time keeps a working oracle at every step.
The cost is that each stage needs its own seam, its own correctness check and its own
decision about whether the device actually wins. The sections below are the failure
modes that pattern hits, roughly in the order they bite.

The advice is written for stencil, mesh, particle and linear-solve codes alike: where
a term is domain-specific, read "element" as a cell, node, particle, dof or matrix row
and "adjacency" as whichever connectivity array the host iterates. The mechanism — an
unverified entry, a reordered sum, a serial dependency, a stale cache, a misleading
timing — is the same in each.

Every item states a check to perform, not an observation from one application. When a
claim depends on the target node, DTK version or a library call, verify it on the
compute node rather than inferring it from an upstream page; the
[Hygon and ROCm reference index](hygon-rocm-index.md) says which source settles which
question.

## Audit the existing seam before implementing

Ports of mature codes often already contain a partially built device seam. Audit it
before adding to it.

- **A device entry with no caller is unverified, not done.** Find the call site. An
  entry written and never wired has never executed, so its transfer contract, bounds
  handling and pointer ownership are all untested.
- **Check that every entry has a transfer contract.** A kernel handed host memory does
  not fail at launch; it faults inside the driver on first touch. That surfaces as a
  device or driver problem, which misdirects the debugging. Grep each entry for the
  upload and download it needs, and treat a missing pair as the defect it is.
- **Check loop bounds separately from arithmetic.** One thread walking the whole
  element, particle or interaction array is `O(nParts²)`. It computes correct numbers
  slowly and presents as a performance problem rather than the design error it is. A
  correct kernel with the wrong complexity passes every small case, so review the loop
  structure directly.
- **Confirm the profiler maps each stage.** A stage with no category mapping has its
  cost attributed to a neighbouring category, so the largest term in a step can read
  as negligible. Measure per task before deciding what is worth porting.

## Preserve the accumulation order

Bit-exact agreement with a CPU oracle needs the same floating-point summation order,
not only the same formula. A scattered or reordered sum differs in the last bits, and
on near-zero cancellation that difference survives the whole solve.

- Enumerate an element's neighbours, stencil entries or interaction partners in the
  order the host visits them. A single ascending pass over the connectivity array
  yields that order; sorting the resulting list, or letting a hash-based container
  decide, breaks it.
- Use atomics only for quantities that are not compared. Operator coefficients
  (implicit spectral radii, off-diagonal matrices, preconditioner diagonals) tolerate
  reordering; residuals, per-face fluxes, accumulated sums and reported fields do not.
  Decide per output, not per kernel.
- Compile the shared formula from one header used by both the host loop and the
  kernel, so the two cannot drift into separate transcriptions. Keep the host source
  as the reference and cite it by file and line in the kernel's comment.
- Disable floating-point contraction on both sides when the gate is bit-exact; a host
  compiler and a device compiler fuse `a*b+c` differently. The build option belongs
  with the port note, not in individual kernels.

## Serial dependence

Successive-over-relaxation and line-Gauss-Seidel sweeps, in-place updates, implicit
time integration, and any element reading a neighbour already updated in the same pass
cannot be parallelised over elements directly. Two options keep the semantics:

- **Level schedule.** Compute each element's distance from the sweep start over the
  same adjacency, launch one kernel per level in order, and run each level's elements
  together. Every dependency points at a strictly lower level, so the sequential
  read-after-write chain is reproduced exactly rather than approximated. Cost: `L`
  launches per sweep.
- **Colour / red-black ordering.** Collapses the levels to a small constant but
  changes the iteration, so the CPU oracle no longer predicts the device answer and
  the numerical gate must be re-derived from measured data.

Estimate before implementing. `L` grows with the diameter of the dependency graph — for
a structured block it is roughly the sum of the three direction counts — and per-level
occupancy is `nElements / L`. Problems with few elements per level lose to launch
overhead no matter how much arithmetic each element does.

Measure the sequential algorithm on the host first, then compare the device result
against that measurement on the same allocation. A sweep that is slower on the device
is a legitimate measured outcome; record its cost model and decide explicitly whether
to keep it enabled, make it optional, or leave it on the host. Do not report it as an
unfinished port, and do not assume more launches or a larger block size will recover
it.

## Data movement

- **Cache only what the topology fixes** — adjacency, level schedules, geometry — keyed
  on the source array's identity and extent. Never cache per-step arrays by pointer:
  long-lived field, grid or state arrays often keep a stable data pointer while their
  contents change, so a pointer-keyed cache serves stale data silently and the results
  still look plausible.
- **Count what is actually re-sent.** Uploading connectivity, geometry or auxiliary
  state the kernel never reads can cost more than the kernel, and it stays invisible
  in a stage table because it hides inside an already-accepted entry. List the
  kernel's real inputs, then delete transfers that are not among them.
- **Give each element type its own upload helper.** A templated buffer alias
  instantiated for the wrong type either fails to compile late or picks an unintended
  overload; integer connectivity planes and real-valued field planes are not
  interchangeable.
- Keep diagnostic transfers behind an explicit mode. A path that copies intermediates
  for comparison must not be the path whose performance is reported.

## Timing and tolerance

- **Read the comparator, not the label.** A gate labelled `1e-12` may compute
  `|a-b| / max(1, |a|, |b|)`; when the compared quantity is of order `1e-6`, that gate
  is `1e-6` relative. Quote the expression, and record the true relative error next to
  the gate number so the two are never confused.
- **Take a speedup from the two arms of one job.** Compute-node allocation and load
  vary; the same case can move several percent between allocations with both arms
  moving together, so a cross-allocation ratio measures the nodes rather than the
  port. State the basis of every number, or it stops being reproducible.
- **Check the timing harness for double counting.** A dispatcher that records a
  duration both on entry and on completion doubles every total. The symptom is task
  totals exceeding wall clock by a near-integer factor; look for it before believing
  any ratio.
- **Track the binary, not the source tree.** A negative result from a binary built
  before the fix it was meant to test has cost whole rounds. Record the revision or
  hash the job compiled, and verify the expected stage strings are present in the
  binary before reasoning about its output.
- Distinguish fixed cost from per-step cost. A whole-run wall clock on a short run is
  dominated by initialization and output; report iteration cost separately, and do
  not extrapolate a short-run speedup to production without measuring it.

## Reporting a partially ported chain

A stage-at-a-time port is complete only when every stage the case exercises has been
moved, measured and numbered. Until then:

- Report per-stage speedups and the end-to-end number separately; a fast stage does not
  imply a fast step when a serial stage dominates.
- State a slower stage with its cost model, and say whether it is enabled, optional, or
  bypassed, so a later run does not inherit an unexplained regression.
- Keep the CPU path callable for every stage, so a regression isolates to one seam
  instead of the whole chain.
- List the stages that were never moved, and the configurations (multi-rank, other
  precisions, other architectures) in which the port has not been exercised.