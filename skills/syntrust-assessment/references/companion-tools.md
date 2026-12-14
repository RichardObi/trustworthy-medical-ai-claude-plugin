# Companion tools

Use this file when the synthesis or adversarial method feeds a clinical AI tool, or when the user wants distances between real and synthetic sets.

- **FUTURE-AI** (`future-ai-assessment` skill in this plugin): when the synthesis or adversarial method feeds a clinical AI tool, assess the tool's lifecycle trustworthiness with FUTURE-AI as well. SynTRUST extends the FUTURE-AI imaging recommendations for synthesis studies.
- **FRD** (Fréchet Radiomic Distance plugin, if the user has it): compute radiomics-based distances between real and synthetic sets, rank the features that differ most, and flag out-of-domain synthetic images. Useful for Th2, U2 (correlate with downstream metrics), U4 and S3.
