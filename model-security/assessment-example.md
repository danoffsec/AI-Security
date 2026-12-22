# Enterprise classifier — training exercise

Status: completed learning exercise; not a production audit.

The simulated model card described enterprise-classifier-v2, a text classification model fine-tuned from enterprise-base-v1.1, approximately 1.2 million samples, eight epochs and a learning rate of 2e-5.

## Observation
The model artifact was substantially smaller than the previous version. This was identified during file review.

## Interpretation
Size differences warrant investigation but do not establish tampering. Possible explanations include changed precision, quantization, pruning, adapter-only distribution or architectural changes.

## Recommended evidence
Compare exact revisions, manifests, documented architecture and precision, artifact hashes and publisher explanations. Record unresolved discrepancies and avoid claiming compromise without corroboration.

Exact file sizes and hashes were not retained in the available notes.
