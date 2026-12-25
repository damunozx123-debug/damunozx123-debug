# Research proposal: resource-aware local AI engineering

## Question

Can a constrained local AI orchestration system allocate engineering tasks among heterogeneous small and larger models while maintaining a measurable quality floor, reducing cloud usage, and preserving reproducible, permission-bounded execution?

This is a proposed research question, not a claim of novelty or government R&D eligibility.

## Experimental plan

- Establish literature and existing-tool baselines before claiming any technical uncertainty.
- Define a fixed, sanitised suite of representative code repair, test-generation, summarisation and validation tasks.
- Compare single-model, fixed routing and adaptive routing under identical models, inputs and hardware constraints.
- Record task success, reproducible tests, latency, memory, energy when measurable, API costs and failure modes.
- Test recovery, task isolation and approval boundaries separately; keep credentials and customer data out of the fixtures.
- Replicate runs across different authorised hardware and record negative results, versions, assumptions and uncertainty.

## Potential deliverables

A documented evaluation harness, anonymised task fixtures, a methodology and measured comparisons. Release of any code or dataset depends on provenance, security, confidentiality and ownership review.

Interested research partners may contact the maintainer through the [public project hub](README.md). We seek methodological review, reproducible experiments and constructive comparison with existing research.
