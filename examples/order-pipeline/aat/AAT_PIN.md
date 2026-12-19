# AAT reference pin

This directory is a **pedagogical mapping**, not a validated ArchMap / LawPolicy
input for ArchSig.

## Pedagogical pin

Current vocabulary pin for new readings (`change.*.json` and the Annapurna
notes in `READING.md` / `papers/aat-bridge.md`).

| Field | Value |
| --- | --- |
| Repository | https://github.com/iroha1203/AlgebraicArchitectureTheoryV2 |
| Commit | `d481b4e9f76b107b54e6d58fc7551416821bd701` |
| Date (author) | 2026-09-07 |
| Public theory text | https://iroha1203.dev/aat/ |
| Annapurna explainer (non-primary) | https://zenn.dev/iroha1203/articles/386c09eacbfabc |

## SAGA-era fixture pin (footnote)

Existing `archmap.lawful.json`, `archmap.violating.json`, and `law_policy.json`
keep their original `aatPin`. Do not rewrite them when the pedagogical pin
moves.

| Field | Value |
| --- | --- |
| Commit | `89396ac98c84ee332bcb8ae85ee863f13c84e042` |
| Date (author) | 2026-07-26 |
| Tooling guideline (at that commit) | `docs/tool/guideline.md` |
| LawPolicy note (at that commit) | `docs/tool/law_policy.md` |

## SAGA paper identity

| Field | Value |
| --- | --- |
| Version DOI | https://doi.org/10.5281/zenodo.21605207 |
| Concept DOI (latest) | https://doi.org/10.5281/zenodo.21603761 |
| arXiv | https://arxiv.org/abs/2608.21458 (2026-08-20; text Version 1.0.1) |
| Release tag | `saga-paper-v1.0.0` |
| Tag commit | `5246d5326f01c0879f2305d9a7872d35e97c9380` |
| Japanese explainer (non-primary) | https://zenn.dev/iroha1203/articles/084d26f42dde32 |

The pedagogical pin, the SAGA-era fixture pin, and the paper tag are **not**
auto-tracked to each other. Keep them separate unless vocabulary compatibility
is explicitly re-verified.

SAGA remains the public citation for the local-to-global capability proof.
The arXiv record is the same preprint, not a journal publication.

## Later public papers (not the pedagogical pin)

These records are later public citations. They do **not** move the pedagogical
pin, the SAGA-era fixture pin, or the SAGA version DOI.

### Rising Sea (foundations)

| Field | Value |
| --- | --- |
| Title | *Foundations of Algebraic Architecture Theory: A Rising Sea of Geometry, Transport, Comparison, and Reconstruction* |
| arXiv | https://arxiv.org/abs/2609.27638 (2026-09-23) |
| Version DOI | https://doi.org/10.5281/zenodo.22913489 |
| Concept DOI (latest) | https://doi.org/10.5281/zenodo.22913488 |

### SHIGURE

| Field | Value |
| --- | --- |
| Title | *SHIGURE: Connecting Software Architecture Analysis and Evolution in One Geometry* |
| arXiv | https://arxiv.org/abs/2612.22869 (2026-12-14) |
| Version DOI | https://doi.org/10.5281/zenodo.25205222 |
| Concept DOI (latest) | https://doi.org/10.5281/zenodo.25205221 |

SHIGURE is the AAT edition that introduces schemes and stacks. Both later
papers are preprints, not journal publications.

## Public monograph and upstream progress (checked 2026-12-19)

| Field | Value |
| --- | --- |
| Public theory text | https://iroha1203.dev/aat/ |
| Form (checked 2026-12-19) | 7-part, 24-chapter monograph, plus Appendices A–E |
| Upstream default branch | `main` |
| Last push (checked 2026-12-19) | 2026-12-19 |
| Pedagogical pin vs `main` (checked 2026-12-19) | `main` is 7580 commits ahead of `d481b4e9…` |
| ArchSig release | [v0.6.0](https://github.com/iroha1203/AlgebraicArchitectureTheoryV2/releases/tag/v0.6.0) (2026-12-11) |

The pedagogical pin stays at `d481b4e9…`. Upstream progress is recorded here
so readers can see that the public repository moved; it is not a pin update.

## What we do **not** claim

- Schema validation success against `archmap/v0.5.4` or `law-policy/v0.5.4`
- That running ArchSig on these files is supported or meaningful
- Lean theorems, including the Annapurna package (G-101–G-118), obstruction
  ideal sheaf computation, or Čech / H¹ values
- That a chosen observation map losing a distinction proves
  information-theoretic loss for every observation
- SFT / FieldSig forecasts
- Reproduction or endorsement of the SAGA paper release identity
- Reproduction of the Rising Sea reconstruction theorem, SHIGURE scheme /
  stack results, or the public monograph
- That later preprints are journal publications, or that they replace SAGA
  as the local-to-global capability citation

Vocabulary alignment is documented in `READING.md` and `../../../papers/aat-bridge.md`.
