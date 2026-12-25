# Public development roadmap

Priorities are proposed engineering milestones, not promised delivery dates. See [the project hub](README.md) for available evidence.

| Priority | Workstream | Acceptance evidence |
| --- | --- | --- |
| P0 | Engineering reliability | Reproducible tasks, deterministic test reports, bounded permissions, failure/recovery tests |
| P0 | Android delivery | Buildable revisions, checksum and certificate verification, real-device smoke tests, safe update path |
| P0 | Private diagnostics integration | Explicit scope, isolated data, repeatable report export and independent security review |
| P1 | Local model evaluation | Comparable workloads, measured latency, resource consumption and answer/task correctness |
| P1 | Public contribution workflow | Reviewed public fixtures, documented APIs, reproducible issue templates, attribution and licensing review |
| P1 | Product validation | Anonymised, consented pilot feedback, documented acceptance criteria and willingness-to-pay evidence |
| P2 | Research collaboration | Documented technical uncertainty, systematic experiments, repeatable results and clear IP terms |

## Next practical contributions

1. Reproduce one public project's build or tests on an independently owned environment.
2. Improve documentation and regression coverage with synthetic inputs.
3. Review mobile permission recovery and secure update behavior on supported Android devices.
4. Propose testable improvements to local AI scheduling, resource accounting or reproducibility.
5. Discuss wider integration only after the existing public work demonstrates reliability.

## Status conventions

- **Source**: code is present on the named branch.
- **CI verified**: an associated automated run succeeded; not a live or device test.
- **Preview**: a specifically listed artifact exists, with release limitations.
- **Device accepted**: documented physical-device testing on an exact artifact.
- **Production**: release, security, privacy and operational checks all passed.

No planned work is counted as complete until evidence exists.
