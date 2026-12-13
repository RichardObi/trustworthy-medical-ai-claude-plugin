---
name: syntrust-assessment
description: Assess or design the validation of medical image synthesis and adversarial-learning studies with SynTRUST (Osuala et al., Medical Image Analysis 2023) - 26 measures of thoroughness, reproducibility, usefulness, scalability and tenability, rated essential, desirable or recommended. Use it to review or score a paper, preprint, thesis chapter or report proposing a generative model (GAN, diffusion, VAE), synthetic data, image-to-image translation, synthetic augmentation, adversarial training, domain adaptation, anomaly detection or a synthetic-data metric; audit a released generative model or synthetic dataset; plan your own synthesis study's evaluation; write reviewer comments; or rate many studies for a meta-analysis. Also use it, adapted, for synthetic tabular, signal or text health data, and whenever someone asks how trustworthy or well-validated a synthetic data or GAN paper is.
---

# SynTRUST assessment

SynTRUST (Synthesis Study Trustworthiness Test) is a meta-analysis framework for judging how rigorously a study validates generative models, synthetic data or adversarial training in medical imaging. It has 26 measures under five principles (**T**horoughness, **R**eproducibility, **U**sefulness, **S**calability, **T**enability), each rated 1 essential, 2 desirable or 3 recommended. It was derived from a review of 164 cancer imaging publications, refined to extend the FUTURE-AI imaging recommendations, and applied to 16 representative studies.

Source: Osuala R, Kushibar K, Garrucho L, Linardos A, Szafranowska Z, Klein S, Glocker B, Diaz O, Lekadir K. *Medical Image Analysis* 2023;84:102704 (open access under a Creative Commons Attribution licence).

The authors present SynTRUST both as a **way to evaluate studies** and as a **guideline for designing new ones**. This skill supports both, and keeps judgments tied to evidence and calibrated to how the authors applied their own framework.

## Reference files (read as needed)

| File | Read when |
|---|---|
| `references/measures.md` | Always, before judging: official definitions and ratings, judging rules, calibration notes, easy-to-get-wrong facts |
| `references/calibration-examples.md` | Before any scoring: the authors' ratings of 16 studies and why studies failed; required for meta-analyses |
| `references/synthetic-data-evaluation.md` | Designing an evaluation, recommending fixes, or judging whether metrics are adequate (fidelity, diversity, condition adherence, utility, privacy, fairness) |
| `references/applications.md` | Deciding whether a study is in scope; adapting to non-imaging data (tabular, signals, text, simulation); who uses SynTRUST for what |
| `references/output-templates.md` | Before writing any output |

## Step 1. Identify the job

| Mode | Typical request | Template (output-templates.md) |
|---|---|---|
| A. Appraise a study | "Rate this GAN/diffusion/translation paper with SynTRUST", "how trustworthy is this synthetic data study?" | 1 |
| B. Design an evaluation | "Plan the evaluation of my synthesis study", "what experiments do reviewers expect?" | 2 |
| C. Audit a release | "Assess this generative model on Hugging Face / medigan / this synthetic dataset" | 3 |
| D. Meta-analysis or systematic review | "Rate these 30 papers with SynTRUST" | 4 |
| E. Peer review or editorial | "Write reviewer comments on validation rigour" | 5 |
| F. Author self-check | "Check my manuscript before submission" | 6 |
| G. Explain or teach | "What does Te5 require?" | Plain answer with measure IDs |

Then decide scope with `applications.md`: in original scope (generative models, synthetic data or adversarial training in medical imaging, including translation, augmentation, denoising, domain adaptation, anomaly detection, federated or private synthesis, synthetic-data metrics and progression modelling), or an **adaptation** (other health data types, simulation). For adaptations, say so in the output and use the adapted readings. If synthesis is only incidental to the study, say most measures do not apply and assess only what is relevant.

## Step 2. Gather the evidence

- Read the whole study: methods, data and split descriptions, results tables, supplements, data and code availability statements and the limitations section. Evidence for Th1, Th3, Th5 and R2–R4 is often in tables, footnotes or the supplement.
- Check availability claims when you can (repository exists and contains the method; weights are publicly available; the dataset is public). If you cannot check, report what the paper states and mark it as unverified.
- For releases (mode C), read the model card or repository documentation, licence, training data description and any associated paper.
- Record the location of each piece of evidence as you go.

## Step 3. Judge all 26 measures

Go in order Th1–Th8, R1–R4, U1–U4, S1–S5, Te1–Te5, using `measures.md`:

- **Status**: Met · Partially met · Not met · Not reported · Not applicable (with a reason). Every Met or Partially met needs a location in the source (section, table, figure or page) and a short quote or paraphrase. This includes availability measures (R2–R4): cite where the paper names the dataset, code or weights, and then the location you checked. If the paper does not mention a resource that you verified is public, cite where you verified it and say that the paper does not point to it. If you cannot point to evidence, the status is Not reported.
- **Calibrate to the authors' strictness**, from `calibration-examples.md`:
  - Th1 hinges on at least 30 test *patients* in total, added up across all test sets and folds (two test sets of 18 and 21 pass); many images from few patients fails. For 3D data, count volumes as cases. When a public image-level dataset gives no patient counts, a test split of about 20% with well over 100 images passes.
  - Th2 counts metric families: sensitivities at several operating points plus their average are one metric.
  - Th3 fails with a single static split; it needs mean and spread over repeated runs or folds (indicatively 3 or more seeds or 5-fold cross-validation; the authors also accepted 2-fold cross-validation with repeated runs).
  - Th5 needs a leakage-free test set built by a described, deliberate procedure (stated selection criteria, a purpose-built or stratified benchmark, grouping by pathology or modality, leave-one-out); random or undescribed splits are Partially met at best.
  - U1 is met by a recognised clinical task: a downstream task, or the image-to-image task itself when it is an established clinical problem compared with ground truth (contrast synthesis, denoising, motion correction, dose prediction). Only generic generation or representation quality fails.
  - U2 needs a quality signal (synthetic-data metrics, adversarial loss or discriminator behaviour) and a usefulness signal for a clinical task on the same runs, shown so their relation can be judged: a correlation, a plot of one against the other, or the two side by side. Quality metrics alone (FID, PSNR, SSIM) are Partially met; so is a study with no clinical task.
  - Th4 is met by one fair, closely matched baseline under the same data (often the downstream model without the intervention); missing further comparisons are recommendations, not failures.
  - Te2 needs an actual analysis of how patient-related or selection bias (age, sex, ethnicity, sites, inclusion criteria) transfers to the model; a generic limitations sentence, or class prevalence alone, is not enough.
  - R2 needs a public dataset behind the experiments (a public source cohort suffices even if the exact case list or labels are not released); "on request" does not count. R3 needs a public repository that contains the method; "will be released" counts only if you can verify it was released.
- **Interpret Te1 by study type**: conditional generation (conditions present in outputs), unconditional generation (outputs belong to the intended class or domain), adversarial training (the property the adversary enforces is verified). State which reading you used.
- When the abstract and methods disagree, trust the methods and note it.
- For the recommended measures, judge them just as carefully; the paper did not rate them, so there are no calibration examples. Explain borderline calls.
- If a study you assess is one of the 16 in `calibration-examples.md`, your binary ratings of the 14 rated measures should match the authors'. Flag any disagreement with its reason.
- **The 14-measure ✓/✗ summary never uses N/A.** The authors rated every study on all 14, so decide each one with the study-type readings above (Te1, U1, U2). Use Not applicable only for recommended measures, and only in the full table.
- **Leakage (Th5)** means test patients' data reached the training of the generator or of the downstream model whose results are claimed. Splits at the level of image patches, slices or images that place the same patient on both sides are leakage. Comparing generated samples with real images from the training distribution (eg, for FID) is usual practice and not leakage in itself; say which reference set was used.

## Step 4. Synthesise

- Counts by tier: Essential x/6, Desirable y/8, Recommended z/12 met (partials and not-applicable reported separately). This is a summary; SynTRUST defines no weighted score.
- For studies that produce synthetic data, a one-line profile per dimension (fidelity, diversity, condition adherence, utility, privacy, fairness), from `synthetic-data-evaluation.md`.
- **Implications for the claims**: which conclusions are well supported, which are fragile and why. This is the most useful part for readers; tie every point to measure IDs.
- Concrete fixes, essential and desirable first, using the metric families and designs in `synthetic-data-evaluation.md`.

## Step 5. Deliver

- Use the matching template in `output-templates.md`; keep the full 26-row table for assessments.
- A single appraisal can go in the reply. Longer or shareable outputs (full reports, evaluation plans) go into a document or artifact when the environment offers one. Batch ratings go into a table or spreadsheet with one row per study.
- Cite the framework at the end: Osuala R, et al. Data synthesis and adversarial networks: A review and meta-analysis in cancer imaging. *Medical Image Analysis* 2023;84:102704.
- Add the caveats: reporting is not practice; tier counts are not an official score; adapted readings are labelled as adaptations.

## Batch work (meta-analyses)

- Fix the codebook first (status definitions, Te1 reading per study type, adapted readings if any). Calibrate on two or three of the 16 rated studies before rating new ones.
- Rate one study at a time with the same steps and keep evidence per measure.
- For dozens of studies, if a tool for reading many documents in parallel is available, use it with this skill's measure definitions and calibration notes pasted into its instructions. Otherwise process in batches and save as you go.
- Report per-measure frequencies (denominator excludes Not applicable) and the paper-comparable binary for the 14 essential and desirable measures, so results can be compared with the original meta-analysis. Suggest double rating a sample with Cohen's kappa.

## When the user is not available to answer

Assume the full 26-measure appraisal for a single study, or the 14-measure paper-comparable binary for a batch. State the assumption and the scope decision at the top, then proceed.

## Things to avoid

- Presenting the skill's judging rules, adapted readings or the six data dimensions as part of the original 26-measure table. Keep the official definitions and IDs intact, and label additions.
- Inventing evidence, numbers or quotes. Quote briefly and only what the source says.
- Calling a study "SynTRUST certified" or giving it a pass/fail grade. Report what is met.
- Treating generic quality scores (FID, realism ratings) as proof of usefulness when no clinical task was tested (U1), reporting quality without relating it to usefulness as U2 Met, or treating "synthetic" as proof of privacy (Te5).

## Companion tools

- **FUTURE-AI** (`future-ai-assessment` skill in this plugin): when the synthesis or adversarial method feeds a clinical AI tool, assess the tool's lifecycle trustworthiness with FUTURE-AI as well. SynTRUST extends the FUTURE-AI imaging recommendations for synthesis studies.
- **FRD** (Fréchet Radiomic Distance plugin, if the user has it): compute radiomics-based distances between real and synthetic sets, rank the features that differ most, and flag out-of-domain synthetic images. Useful for Th2, U2 (correlate with downstream metrics), U4 and S3.
