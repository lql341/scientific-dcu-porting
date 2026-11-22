# Changelog

## 0.5.0 (2026-11-22)

- Add `references/device-stage-porting.md` for stage-by-stage ports of an existing
  CPU chain: auditing device entries that have no caller, preserving the host
  summation order, dependency-level versus colour ordering for serial sweeps,
  partition-only caching of device state, and the timing/tolerance basis rules.
- Add a `Stage-by-stage porting` section to `SKILL.md` and cross-link it from the
  playbook's memory section.

## 0.4.1 (2026-10-22)

- Forbid self-certification loops in the numerical contract: acceptance
  thresholds come from the measured CPU oracle; smoke/engineering outputs
  must be labeled `engineering_validation(smoke)` and never promoted to
  correctness evidence; reported metrics must trace to execution logs.
- Enforce the tolerance-baseline contract in `check_evidence.py`: a baseline
  must cite a numeric limit tied to an error metric and must not read as
  self-set or unmeasured.

## 0.4.0 (2026-10-22)

- Add offline tooling: `scripts/compare_oracle.py` (CPU-oracle comparison with
  finite/positivity/conservation invariants and JSON evidence reports),
  `scripts/check_evidence.py` (case-card lint), `scripts/validate.py` (repo
  self-checks) and the `scripts/probe_compute_node.sbatch` probe template.
- Add `assets/cases/` for measured porting case cards, with a template and
  lint-enforced evidence contract.
- Add unit tests (`tests/test_scripts.py`) and a cross-platform validate
  workflow.
- Add Claude Code plugin manifests and `scripts/install.sh` for Codex/Claude
  Code installation; the skill remains agent-neutral.

## 0.3.1 (2026-10-22)

- State the skill-role boundary: this is a porting/migration capability, not an
  application entry point; applications are authored with scnet-app and use
  scnet-hpc as the foundation.

## 0.3.0 (2026-10-22)

- Fold the reusable mature-application regression and same-basis performance
  checks from the retired standalone OneFLOW workflow into the porting playbook.
- Keep the capability abstract: CPU normal/strict oracles, target backend
  contract, separate build matrix, same-basis benchmark and explicit numeric
  comparison.

## 0.2.1 (2026-10-22)

- Condense the incremental version-migration guidance into a short checklist.

## 0.2.0 (2026-10-22)

- Add a version file.
- Add incremental version-migration guidance for mature applications, distinct
  from from-scratch kernel ports.
- Clarify user-level module naming, blank-account assumptions, local host
  platforms and MPI/transport revalidation.

## 0.1.0 (2026-10-19)

- Initial scientific DCU porting skill.
