# NOTICE — HAI-DEF derivative & compliance

This repository distributes **PersonalFamilyHealth**, a derivative work of Google's `google/medgemma-4b-it` (the "Base Model"), released under Google's **Health AI Developer Foundations (HAI-DEF) Terms of Use**.

## License pass-through

- Use of the adapter is governed by the same HAI-DEF Terms of Use and the HAI-DEF Prohibited Use Policy as the Base Model. By using these files you accept those terms; they flow through to every downstream user.
- Refer to the Hugging Face model card for the full license section: https://huggingface.co/huifer/PersonalFamilyHealth-Record-MedGemma-4B-LoRA

## Modified files (HAI-DEF marking obligation)

- `adapter_model.safetensors` — **the LoRA adapter; this is the modified/derived artifact**
- `adapter_config.json` — adapter configuration

## Unmodified base artifacts (packaging)

- `tokenizer.json`, `tokenizer_config.json`, `processor_config.json` — verified identical to the public base model artifacts
- `chat_template.jinja`, `training-manifest.json` — packaging/convenience artifacts

## Scope & safety

- Research artifact. **Not a medical device.** Does not diagnose, dose, or replace professional care; no clinical validation yet.
- No patient data was used in training (synthetic + de-identified templates only).
- Author: **WellAlly Tech** — https://wellally.tech/
