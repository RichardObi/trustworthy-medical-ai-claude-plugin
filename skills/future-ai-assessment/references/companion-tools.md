# Companion tools

Use this file when the work involves synthetic data or generative models, or when the user asks how to measure dataset shift.

- **SynTRUST** (`syntrust-assessment` skill in this plugin): when the work proposes or relies on generative models, synthetic data, image translation or adversarial training, assess the validation rigour of those components with SynTRUST as well. `related-frameworks.md` maps SynTRUST measures to FUTURE-AI items.
- **FRD** (Fréchet Radiomic Distance plugin, if the user has it): to quantify dataset shift between sites or scanners (supports Un3, R1, R3), check synthetic data against real data, or flag out-of-domain inputs (T3).
