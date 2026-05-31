# SOSA DevOps — Regional PII NER Models

Regional fine-tuned GLiNER models powering the SOSA DevOps Privacy Filter.
Each model is independently downloadable — users install only the region they need.
No model weights are bundled in the application.

## Models

| Region | HuggingFace | Size | Labels | Gate F1 (model standalone) |
|---|---|---|---|---|
| 🇳🇴 Norway | [sosa-pii-ner-no-v1.0.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-no-v1.0.0) | ~461 MB | NID (Modulus-11 filtered), bank account, org number, phone | NID 0.76 · Bank 0.86 |
| 🇹🇭 Thailand | [sosa-pii-ner-th-v1.1.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-th-v1.1.0) | ~461 MB | National ID, tax ID, phone, health HRN | NID 0.93 · TAX 0.88 |
| 🇦🇪 UAE | [sosa-pii-ner-ae-v1.0.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-ae-v1.0.0) | ~461 MB | Emirates ID, TRN (15-digit filtered), TIN, mobile, office phone | Emirates ID 0.94 · TRN 0.81 |
| 🇸🇬 Singapore | [sosa-pii-ner-sg-v1.1.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-sg-v1.1.0) | ~461 MB | NRIC/FIN, UEN, phone, health HRN | NRIC 0.98 · UEN 0.73 |

Metrics are exact-span F1 on each region's held-out synthetic validation set,
scoped to region + global labels, with per-label thresholds. Full per-label
numbers and methodology are on each model's HuggingFace card.

## As-deployed performance (model + SOSA post-inference filters)

Two labels have a deterministic post-inference filter in the SOSA sidecar that
raises precision without affecting recall. As-deployed F1 (recall = 1.0):

| Label | Model standalone | + sidecar filter | Filter |
|---|---|---|---|
| 🇳🇴 NO national ID | 0.76 | **0.97** | Modulus-11 checksum (measured on a checksum-valid NID test set) |
| 🇦🇪 AE TRN | 0.81 | **0.97** | digit-only, exactly 15 digits |

The models are a **recall-uplift layer**: they fire broadly (recall ≈ 1.0) and the
sidecar filter plus the always-on regex layer supply precision. A model is never
the sole detection mechanism. Standalone precision is intentionally permissive.

## Architecture

All models are fine-tuned from
[urchade/gliner_large-v2.1](https://huggingface.co/urchade/gliner_large-v2.1)
(DeBERTa-v3-large encoder, 459M parameters, Apache 2.0).

Models operate as a recall-uplift layer on top of the built-in context-gated
regex patterns — never the sole detection mechanism. Deterministic post-inference
filters in the sidecar: Norwegian NID (Modulus-11 checksum) and UAE TRN
(digit-only, 15 digits). Other regional checksum filters (TH NID, SG NRIC) are
handled in the regex layer and tracked for future sidecar promotion.

## Model provenance (pinned)

Published weights verified against these hashes on 2026-05-31.

| Region | Repo | HF revision | `pytorch_model.bin` SHA-256 |
|---|---|---|---|
| NO | sosa-pii-ner-no-v1.0.0 | `347741955e65e10e343b4144cec9d9615f201538` | `6bcde91df5b9301810a5e05988fbab91592f8570e5ebe125219c3bb4957f1836` |
| TH | sosa-pii-ner-th-v1.1.0 | `269f823204ca2b4519fa16b4d06cf553d6a22573` | `699fcd4fc3981e1db47f840aa8c2b59be8ffbb0b2afe607f964e74d6a010474f` |
| AE | sosa-pii-ner-ae-v1.0.0 | `362084d5e0210ec0b0974651fe2d653fb397aab3` | `c7ef875f4563519e3aab189aec244a2e444bb231e230404f68f6004ed5567be6` |
| SG | sosa-pii-ner-sg-v1.1.0 | `65ad0464c2a89e73221a125e890bb55f4e6a299b` | `32022cf0faa626cd23d0aa5c2a46a975cca488d1feb26cd518ee0eb72520e418` |

## License

Apache 2.0 — inherited from base model `urchade/gliner_large-v2.1`.
Commercial use permitted with attribution.

## Training data

Synthetic PII examples only. No real citizen, patient, or employee data
was used at any stage of training or evaluation.

## Usage in SOSA DevOps

Models are downloaded on demand via the Privacy Filter → Region coverage panel.
Users install only the model for their active region (~461 MB each).

## Release history

| Region | Version | Notes |
|---|---|---|
| NO | v1.0.0 | Initial regional release |
| AE | v1.0.0 | Initial regional release |
| TH | v1.1.0 | TAX precision recovery + NID/TAX disambiguation (supersedes v1.0.0) |
| SG | v1.1.0 | Multi-entity co-occurrence fixes (supersedes v1.0.0) |
