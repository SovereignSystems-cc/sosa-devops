# SOSA DevOps — Regional PII NER Models

Regional fine-tuned GLiNER models powering the SOSA DevOps Privacy Filter.
Each model is independently downloadable — users install only the region they need.
No model weights are bundled in the application.

## Models

| Region | HuggingFace | Size | Labels | v1.0.0 Gate |
|---|---|---|---|---|
| 🇳🇴 Norway | [sosa-pii-ner-no-v1.0.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-no-v1.0.0) | ~461 MB | NID (Modulus-11), bank account, org number, phone | NID F1=0.893, Bank F1=0.893 |
| 🇹🇭 Thailand | [sosa-pii-ner-th-v1.0.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-th-v1.0.0) | ~461 MB | National ID, tax ID, phone, health HRN | NID F1=0.974, TAX F1=0.978 |
| 🇦🇪 UAE | [sosa-pii-ner-ae-v1.0.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-ae-v1.0.0) | ~461 MB | Emirates ID, TRN, TIN, mobile, office phone | Emirates ID F1=0.943, TRN F1=0.842 |
| 🇸🇬 Singapore | [sosa-pii-ner-sg-v1.0.0](https://huggingface.co/SovereignSystems-cc/sosa-pii-ner-sg-v1.0.0) | ~461 MB | NRIC/FIN, UEN, phone, health HRN | NRIC F1=0.952, UEN F1=0.714 |

## Architecture

All models are fine-tuned from
[urchade/gliner_large-v2.1](https://huggingface.co/urchade/gliner_large-v2.1)
(DeBERTa-v3-large encoder, 459M parameters, Apache 2.0).

Models operate as a **recall-uplift layer** on top of the built-in context-gated
regex patterns. They are never the sole detection mechanism — always paired with
the SOSA built-in regex layer and, for Norwegian NID, a Modulus-11 checksum
post-filter.

## Weight integrity

| Region | `pytorch_model.bin` SHA-256 |
|---|---|
| NO | `6bcde91df5b9301810a5e05988fbab91592f8570e5ebe125219c3bb4957f1836` |
| TH | `ca6219615d8e6e6f4da39762add863334abc5374ac53eb39b5fa7093f33efbc9` |
| AE | `c7ef875f4563519e3aab189aec244a2e444bb231e230404f68f6004ed5567be6` |
| SG | `070db3ae5b22c7f40cf8037a604262f58a404d17bbf79dd69a26fe9f98edd91f` |

## License

Apache 2.0 — inherited from base model `urchade/gliner_large-v2.1`.
Commercial use permitted with attribution.

## Training data

Synthetic PII examples only. No real citizen, patient, or employee data
was used at any stage of training or evaluation.

## Usage in SOSA DevOps

Models are downloaded on demand via the Privacy Filter → Region coverage panel.
Users install only the model for their active region (~461 MB each).
