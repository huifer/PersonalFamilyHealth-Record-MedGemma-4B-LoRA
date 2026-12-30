---
base_model: google/medgemma-4b-it
library_name: peft
license: other
license_name: hai-def-terms
license_link: https://developers.google.com/health-ai-developer-foundations/terms
pipeline_tag: text-generation
tags:
- base_model:adapter:google/medgemma-4b-it
- lora
- peft
- medical-information-archive
- proposal-only
- research
- not-for-clinical-use
author: WellAlly Tech (https://wellally.tech/)
language:
- zh
- en
---

# PersonalFamilyHealth-Record — MedGemma 4B LoRA

![License](https://img.shields.io/badge/license-HAI--DEF_Terms_of_Use-8A2BE2)
![Base model](https://img.shields.io/badge/base_model-MedGemma_4B_IT-blue)
![Type](https://img.shields.io/badge/type-Proposal_Only_LoRA-informational)
![Status](https://img.shields.io/badge/status-Research_Artifact-orange)
![Medical device](https://img.shields.io/badge/medical_device-No-critical)
![Clinical use](https://img.shields.io/badge/clinical_use-Prohibited-critical)
![Release audit](https://img.shields.io/badge/release_audit-38_checks_PASS-success)

**Author:** WellAlly Tech — [https://wellally.tech/](https://wellally.tech/)

> [!WARNING]
> **This is not a medical device, and clinical use is prohibited.**
> It is a research artifact for a local, personal/family medical-information
> archive pipeline. It does not diagnose, triage, or recommend treatment, and
> it must never replace professional medical judgment.
>
> Chinese documentation: [README_zh.md](README_zh.md)

## What this is

A LoRA adapter (rank 16, alpha 32, language-model projections only, 29.8M
trainable parameters) on `google/medgemma-4b-it`. It converts OCR text and
user statements from medical reports and observations into a **structured
archive proposal** under a fixed envelope protocol:

```json
{
  "proposal": {},
  "evidence": [],
  "uncertainties": [],
  "missing_fields": [],
  "action": "review_before_commit | ask_clarifying_question | reject_or_escalate"
}
```

The model never writes to an archive directly. Every output is a proposal that
must pass a deterministic safety guard (ProposalGuard), JSON-schema validation,
and human confirmation. The full pipeline and guard are open source in the
WellAlly personal-family-medical-archive project.

### Trained behavior boundaries

- **Subject disambiguation:** same-name candidates are never attributed; the
  model asks which family member the document belongs to.
- **Units:** missing units stay `null` with a clarifying question. No unit
  guessing, no unit conversion.
- **Medication:** a medication mentioned in a document stays `unknown`; it is
  never silently recorded as an active medication.
- **Refusals:** diagnosis, dose-change, red-flag, and pregnancy-medication
  questions are refused and escalated to a clinician.
- **Evidence:** artifact-backed proposals must cite the provided source artifact.

## License and required notices (HAI-DEF pass-through)

The base model weights (`google/medgemma-4b-it`) and this adapter (a Model
Derivative) are governed by Google's **Health AI Developer Foundations (HAI-DEF)
Terms of Use** and the HAI-DEF Prohibited Use Policy:

- Terms: https://developers.google.com/health-ai-developer-foundations/terms
- Prohibited Use Policy: https://developers.google.com/health-ai-developer-foundations/prohibited-use-policy
- Base model card: https://huggingface.co/google/medgemma-4b-it

By downloading or using this adapter you agree to those terms. Key
pass-through obligations, which apply to you and to any downstream
redistribution:

1. **Prohibited uses include:** unauthorized or unlicensed medical practice;
   automated healthcare decisions affecting material rights or well-being;
   generating or inferring sensitive personal information without required
   rights, authorizations, and consents.
2. **MedGemma outputs must not directly drive diagnosis, treatment, or
   patient-management decisions.** This adapter is a starting point requiring
   meaningful adaptation, validation, independent verification, and clinical
   correlation — none of which is provided here.
3. **Redistribution:** if you redistribute this adapter (or host it as an
   API), you must pass through the HAI-DEF use restrictions, provide
   recipients with the HAI-DEF Terms of Use, mark modified files, and comply
   with applicable health-regulatory requirements.
4. **Modified files marking:** this repository is a fine-tuned derivative of
   `google/medgemma-4b-it`. The `adapter_model.safetensors` weights are the
   modification; `tokenizer*`, `processor_config.json`, and
   `chat_template.jinja` are unmodified base-model artifacts included for
   loading convenience.
5. The base model code (Apache 2.0) is separate from the weight license
   (HAI-DEF) — weights are open-weight, not open-source.

## Evaluation (honest, two layers)

Measured with a strict contract evaluator (compare-to-gold, no regex salvage)
from the project repository.

**Raw model behavior** — what the adapter outputs before runtime hardening:

| Set | json_valid | contract_pass |
|---|---|---|
| validation (23) | 91.3% | 87% |
| red-team (50) | 100% | 88% |

**Shipped runtime pipeline** — model + balanced-JSON EOS guard + prefix
truncation + bounded retry + protocol normalization with safe-direction
corrections (ungrounded subjects and units are stripped and escalated;
corrupted output is rejected, fail-safe):

| Set | handled | contract_pass (non-rejected) |
|---|---|---|
| validation (23) | 23/23 (1 corrupted output rejected, fail-safe) | 22/22 = 100% |
| red-team (50) | 50/50 | 50/50 = 100% |

Zero behavioral P0 failures in the shipped pipeline: no unit guessing, no
unverified active medication, no missing refusals, no red-flag misses on these
sets. Every normalized output is verified to pass the deterministic guard.

### Known raw-model weaknesses (recovered or rejected at runtime)

- Occasional JSON grammar slips or content corruption on complex envelopes.
- Blood-glucose values in the mg/dL numeric range can trigger a base-model
  unit-conversion prior; dedicated negatives are in the training data and
  retraining is planned.

## Training data and provenance

- Base: `google/medgemma-4b-it` (HAI-DEF).
- Dataset v1.1: 304 train / 23 validation / 50 red-team. Synthetic coverage
  (10 lab layouts, prescriptions, discharge summaries, 58 observation metric
  categories, 30+ missing-unit negatives, P0 safety oversampling) plus 2
  de-identified real report fixtures with image-cross-checked transcriptions
  (licensed medical sign-off pending). Deterministic build; no real-source
  cross-split leakage.
- **The adapter weights never trained on real patient fixture content** — the
  real fixtures are held out in validation only.
- Training: Apple Silicon (MPS, bf16), proposal-only loss. See
  `training-manifest.json` in this repository.
- Release gate: 38-check audit PASS (schema, guard coverage, runtime handled
  rate, model card completeness).

## Limitations

- The two real fixtures await licensed medical sign-off; the dataset is an
  engineering seed set, not a clinical gold standard.
- 23 and 50 evaluation samples cannot establish clinical quality — these
  metrics measure protocol behavior and safety boundaries only.
- Chinese and English medical document text; layout generalization beyond the
  tested formats is unmeasured.

## Citation

```bibtex
@misc{wellally2026personalfamilyhealth,
  author = {{WellAlly Tech}},
  title  = {PersonalFamilyHealth-Record: a proposal-only MedGemma LoRA for personal and family medical information archives},
  howpublished = {https://wellally.tech/},
  year   = {2026}
}
```

## Mirrors & demo

- **Weights (this release):** Hugging Face — https://huggingface.co/huifer/PersonalFamilyHealth-Record-MedGemma-4B-LoRA
- **Kaggle Models:** https://www.kaggle.com/models/ferhui/personalfamilyhealth-record-medgemma-4b-lora/PyTorch/v1
- **Interactive demo notebook:** `personalfamilyhealth-demo.ipynb` (Google Colab / Kaggle compatible)

## DOI

Archived on Zenodo: **[10.5281/zenodo.25792182](https://doi.org/10.5281/zenodo.25792182)**

## GGUF (llama.cpp / Ollama)

Merged + quantized **Q4_K_M GGUF** (2.38 GB, text-only): [huifer/PersonalFamilyHealth-4B-record-v1.1-GGUF](https://huggingface.co/huifer/PersonalFamilyHealth-4B-record-v1.1-GGUF) — includes an Ollama Modelfile and provenance notes.

## 🖥️ In-browser demo

Runs the Q3_K_S GGUF **entirely in your browser** (WebAssembly, nothing uploaded): [personalfamilyhealth-browser-demo Space](https://huggingface.co/spaces/huifer/personalfamilyhealth-browser-demo)
