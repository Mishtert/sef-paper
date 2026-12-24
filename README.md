# SEF: A Multi-Agent Orchestration Framework for Parallel SDLC Execution

[![Paper DOI](https://img.shields.io/badge/Paper_DOI-10.5281%2Fzenodo.18410037-blue)](https://doi.org/10.5281/zenodo.18410037)
[![Data DOI](https://img.shields.io/badge/Data_DOI-10.5281%2Fzenodo.25613401-blue)](https://doi.org/10.5281/zenodo.25613401)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0000--0060--0610-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0000-0060-0610)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Companion repository for the preprint by Mishtert T (Zenodo, 2026).

- Paper: [paper/sef-framework-2026-mishter.pdf](paper/sef-framework-2026-mishter.pdf)
- Paper DOI: [https://doi.org/10.5281/zenodo.18410037](https://doi.org/10.5281/zenodo.18410037)
- This repository, archived on Zenodo: [https://doi.org/10.5281/zenodo.25613401](https://doi.org/10.5281/zenodo.25613401)

## Abstract

Traditional software development lifecycles impose serial handoffs between
specialized roles (Product, Dev, QA, Review), introducing coordination latency
and context degradation. The Synchronous Engineering Framework (SEF) is a
multi-agent orchestration system that executes SDLC phases in parallel through
four mechanisms:

1. A state machine coordinating heterogeneous AI agents via shared context.
2. A pre-implementation validation protocol blocking development until
   acceptance criteria are testable.
3. A provenance graph tracing dependencies from requirements to implementation.
4. A pattern learning system surfacing prior solutions via semantic retrieval.

SEF is implemented on the Model Context Protocol (MCP) and evaluated across 18
repositories. The full abstract, method and results are in the paper.

## What is in this repository

| Path | Contents |
|---|---|
| `paper/sef-framework-2026-mishter.pdf` | The preprint, identical to the Zenodo file. |
| `paper/latex/` | LaTeX source, identical to the Zenodo source archive, plus `references.bib`. |
| `data/validation_gate_calibration/` | The two 20-item acceptance-criteria datasets used for the validation gate calibration (Section 7 of the paper). |

### Calibration datasets

Each file is a JSON list of 20 synthetic acceptance criteria with ground-truth
labels:

| Field | Meaning |
|---|---|
| `id` | Item id: `AC-001` to `AC-020`, or `AC-G001` to `AC-G020` in the Gherkin set. |
| `text` | The acceptance criterion. |
| `is_ambiguous` | Ground-truth label for the ambiguity predicate. |
| `has_test_strategy` | Ground-truth label for the test strategy predicate. |
| `strategy_text` | The test strategy paired with the criterion. |

`dataset.json` holds free-form criteria. `dataset_gherkin.json` mixes criteria
written in Given/When/Then form (13 of 20) with criteria that are not.

## What is not in this repository

The SEF production code, the full handoff logs and the context graphs are
proprietary, as stated in the paper's reproducibility checklist. Sanitized
examples of each are in Appendix B of the paper.

## Citation

Use the "Cite this repository" button on this page, or:

```bibtex
@misc{t2026sef,
  author    = {T, Mishtert},
  title     = {SEF: A Multi-Agent Orchestration Framework for Parallel SDLC Execution},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.18410037},
  url       = {https://doi.org/10.5281/zenodo.18410037}
}
```

## License

Paper, LaTeX source and datasets are released under
[CC BY 4.0](LICENSE), the same license as the Zenodo record.
