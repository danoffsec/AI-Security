# AI model security audit framework

Working baseline, December 2026. Record evidence, source, exact revision, status (verified / concern / unknown / not applicable), impact and recommended action for each item.

| Area | Review criteria |
|---|---|
| Publisher | Identity, reputation, ownership and contact |
| Provenance | Base model, exact revision, lineage and documented changes |
| Data | Dataset origins, licensing, consent and provenance |
| Artifacts | Serialization safety, hashes, signatures and expected files |
| Dependencies | Bundled code, dependency inventory and review status |
| Architecture | Parameter count, precision, file size and explanations for pruning, quantization or adapters |
| Privacy | Documented PII and secret filtering, retention and minimization |
| Training | Methodology, validation split, contamination risks and reproducibility |
| Performance | Evaluation metrics, intended use and known limitations |
| Adversarial evaluation | Documented safety and robustness evaluation in authorized environments |

## Reporting
Record scope, evidence, uncertainty, severity rationale, recommended remediation and retest criteria. Missing evidence is not proof of compromise. Avoid executing untrusted artifacts during initial review.
