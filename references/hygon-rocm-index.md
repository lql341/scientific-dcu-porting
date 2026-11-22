# Hygon DCU and ROCm reference index

Which source settles which porting question. Read a Hygon source first for anything
about the installed toolchain, then the ROCm upstream documentation for API shape,
programming model and method. A ROCm capability statement does not establish that the
DTK version on the target node provides the same thing.

The compute node is the source of truth. These pages explain and locate; they do not
override `module list`, the compiler version, `rocminfo`, or a probe run on the
allocated node.

## Reference boundary

| Name | What it is | What it must not be read as |
|---|---|---|
| SourceFind | Hygon developer community and resource portal | An installed package |
| DTK | Hygon development kit for DCU: HIP, compiler, runtime, math and communication libraries, analysis tools | A verbatim copy of an AMD ROCm release |
| DAS | DCU application software stack: framework adapters, inference engines, operator libraries | A profiler or debugger |
| ROCm | AMD upstream GPU software ecosystem: shared API and general method | A release pinned to the installed DTK |
| `gfx` target | The architecture the compute node actually exposes | A constant inferable from a product or marketing name |

Hygon driver, VBIOS, DTK installation, supported operating systems and DCU model
combinations are settled by the current SourceFind product selection. Prefer the
installed software and the compute-node probe over any example on a documentation
page.

## Pick an entry point by task

| Task | Hygon source | ROCm upstream | Acceptance evidence |
|---|---|---|---|
| Deploy a new machine or OS | [DCU operations guide](https://developer.sourcefind.cn/developer-channel) | [DTK document tree](https://download.sourcefind.cn:65024/1/main/latest/Document), installation manual for the target version | `module list`, compiler version, `rocminfo` |
| Write a HIP program | HIP/DCC manual for the installed version, from the [DTK resource page](https://developer.sourcefind.cn/dtk) | [HIP programming model](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/programming_model.html), [runtime API](https://rocm.docs.amd.com/projects/HIP/en/latest/reference/hip_runtime_api_reference.html) | Minimal kernel compiles and runs on the node |
| Port an existing GPU code | GPUfusion and CUDA-compatibility material from the DTK resources | [HIP porting guide](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_porting_guide.html), [HIPIFY](https://rocm.docs.amd.com/projects/HIPIFY/en/latest/) | Build passes and numerical/boundary tests pass |
| Use math libraries | rocBLAS, FFT, SPARSE and SOLVER manuals for the target DTK version | [ROCm core library index](https://rocm.docs.amd.com/en/latest/components/core.html) | Data type, layout, precision and numerical result tests |
| Multi-device or cross-node communication | RCCL and DUSHMEM manuals in the target DTK | [RCCL](https://rocm.docs.amd.com/projects/rccl/en/latest/) | Topology check, collective and failure-path tests |
| Profile and debug | Performance analysis, debugger and monitor material from the DTK resources | [Compute Profiler](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/), [Systems Profiler](https://rocm.docs.amd.com/projects/rocprofiler-systems/en/latest/), [ROCgdb](https://rocm.docs.amd.com/projects/ROCgdb/en/latest/) | Repeatable trace or metric, stated time range and command |
| Container deployment | Container steps in the [DCU operations guide](https://developer.sourcefind.cn/developer-channel) | [Image registry](https://harbor.sourcefind.cn:5443/) | Device mapping inside the container, driver/user-space compatibility, smoke test |
| Resolve an install or adaptation problem | [Document center](https://developer.sourcefind.cn/document/) | [SourceFind forum](https://forum.sourcefind.cn/), [DAP](https://dap.sourcefind.cn/) | Full version set, minimal reproduction, compute-node output |

The SourceFind [DCU getting-started guide](https://developer.sourcefind.cn/gitbook/dcu_tutorial/index.html)
walks the full installation flow by product and OS version. It may redirect to a
unified login, so it is not a suitable entry point for an unattended script.

## Hygon core resources

These are index pages; the specific installer and manual are reached by selecting a
product and version from them.

| Resource | Purpose |
|---|---|
| [DCU operations guide](https://developer.sourcefind.cn/developer-channel) | Select DCU product, OS and version; driver, VBIOS, DTK, DAS, container deployment |
| [DTK resource page](https://developer.sourcefind.cn/dtk) | DTK stack overview, release notes, tutorials, documents, FAQ |
| [DTK download tree](https://download.sourcefind.cn:65024/1/main) | Per-version installers and the matching `Document` directory |
| [Latest DTK documents](https://download.sourcefind.cn:65024/1/main/latest/Document) | Browse the newest manuals; the installed version still governs |
| [DAS resource library](https://developer.sourcefind.cn/das) | Framework adapters, inference engines, operator libraries, version constraints |
| [Document center](https://developer.sourcefind.cn/document/) | Official document search; some pages require a browser session |
| [DAP](https://dap.sourcefind.cn/) | Development and adaptation platform entry |
| [DCU getting-started guide](https://developer.sourcefind.cn/gitbook/dcu_tutorial/index.html) | Product- and OS-oriented installation tutorial |
| [SourceFind forum](https://forum.sourcefind.cn/) | Community search for runtime, compiler, math-library and adaptation issues |

## Reusable ROCm material

ROCm documentation is the better source for general programming semantics, API shape,
library interfaces and profiling method. For DTK installation, availability, target
architecture, precision support, tool commands and performance numbers, the Hygon
version of the document and the target-node measurement still decide.

| Scope | Entry | How to reuse it |
|---|---|---|
| HIP overview | [HIP documentation](https://rocm.docs.amd.com/projects/HIP/en/latest/) | Language, runtime, tutorials and error model |
| Structured study | [AMD ROCm programming guide](https://rocm-handbook.amd.com/projects/amd-rocm-programming-guide/en/latest/) | Connect HIP, libraries, tools and optimization by topic; return to versioned component docs for exact API |
| Programming model | [HIP programming model](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/programming_model.html) | Threads, memory hierarchy, kernels and synchronization generally transfer |
| Runtime API | [HIP runtime API](https://rocm.docs.amd.com/projects/HIP/en/latest/reference/hip_runtime_api_reference.html) | Interface semantics; confirm the DTK headers and runtime actually provide the call |
| CUDA migration | [Porting guide](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_porting_guide.html), [API syntax mapping](https://rocm.docs.amd.com/projects/HIP/en/latest/reference/api_syntax.html), [HIPIFY](https://rocm.docs.amd.com/projects/HIPIFY/en/latest/) | Concepts and mechanical translation transfer; GPUfusion, compiler and target architecture follow the Hygon sources |
| Performance method | [Performance guidelines](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/performance_guidelines.html) | Measurement, memory access, occupancy and synchronization method; do not carry over AMD-specific metrics or tuning conclusions |
| Math and communication libraries | [ROCm core SDK components](https://rocm.docs.amd.com/en/latest/components/core.html), [RCCL](https://rocm.docs.amd.com/projects/rccl/en/latest/) | Find API through the index; library names, versions, data types and topology follow DTK |
| Devices and topology | [rocminfo](https://rocm.docs.amd.com/projects/rocminfo/en/latest/) | Understand the output structure; device name, `gfx` target and topology must be confirmed on the node |
| Debug and profiling | [ROCgdb](https://rocm.docs.amd.com/projects/ROCgdb/en/latest/), [Compute Profiler](https://rocm.docs.amd.com/projects/rocprofiler-compute/en/latest/), [Systems Profiler](https://rocm.docs.amd.com/projects/rocprofiler-systems/en/latest/) | Debug and profiling concepts; whether the tool ships with DTK, its commands and its metrics are measured |
| Environment variables | [ROCm environment variables](https://rocm.docs.amd.com/en/latest/reference/environment-variables/index.html) | Variable semantics; do not stack global overrides instead of using a module or the vendor runtime |
| Floating-point contraction | [Clang floating-point flags](https://clang.llvm.org/docs/UsersManual.html#controlling-floating-point-optimizations) | Semantics of `-ffp-contract` and related flags; applicable to both host and device compilation |

### Do not carry these over

- ROCm install commands, distribution repositories, driver combinations and product
  compatibility matrices.
- AMD GPU architecture, ISA, compute-unit counts, memory sizes and interconnect
  topology.
- "The latest ROCm supports API X" read as "the installed DTK and DCU support X".
- Upstream profiler launch arguments, available counters, output fields and
  performance baselines.
- Triton, FP8, INT8, fused-operator, communication-algorithm or framework-backend
  capabilities not verified on the target node.

A DTK release may correspond to a particular ROCm baseline. Confirm that mapping in
the DTK release notes before opening a ROCm page, and treat neither `latest` nor a
`docs-*` tree as the API contract of the installed DTK.

## Minimum environment probe

Confirm the software source and the actual device on the target compute node, not
only on a login node or in an installation directory:

```bash
module list
command -v dcc || true
command -v hipcc || true
command -v rocminfo || true
hipcc --version || true
rocminfo || true
```

Record `module list`, the compiler version, and the device name and `gfx` target from
`rocminfo`. Those fields distinguish a driver problem, a DTK problem, a target
architecture mismatch and an application defect. Derive `CMAKE_HIP_ARCHITECTURES`
from the measured `gfx` value rather than from a product name.

When a build or run fails, keep one explicit module and runtime combination and
narrow from there:

- `rocminfo` shows no device: driver, device permission or runtime environment.
- `rocminfo` is fine but HIP compilation fails: DTK compiler, target architecture or
  an incomplete installation.
- A HIP binary runs but produces wrong numbers: application or kernel defect; the
  toolchain is working well enough to execute.
- Only the profiler fails: tool availability and counter support on the target
  device, not the computational code.

## Related resources

| Resource | Purpose |
|---|---|
| [Code repository](https://developer.sourcefind.cn/codehub) | Examples, adapted code and projects; confirm licence and version before use |
| [Model repository](https://developer.sourcefind.cn/modelzoo) | DCU model resources; still verify on the target DTK and framework |
| [Image registry](https://harbor.sourcefind.cn:5443/) | Container images; confirm login, tag and pull permission |
| [Scientific computing](https://dos.sourcefind.cn:50275/portal/#/home) | Scientific-computing software and services |
| [C86 DevKit](https://c86.sourcefind.cn/documents) | Hygon CPU/C86 material; not part of the DCU/DTK stack |

SourceFind pages and download trees change. When an entry stops resolving, search
again from the operations guide, the DTK resource page or the DAS library rather than
treating a temporary detail page, a login redirect or one release's installer as a
stable address.