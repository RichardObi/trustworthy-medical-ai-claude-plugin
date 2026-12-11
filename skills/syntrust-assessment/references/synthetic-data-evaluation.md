# Evaluating synthetic data: dimensions, metric families and how they map to SynTRUST

Use this file when designing a study's evaluation (design mode), recommending fixes, or judging whether the metrics a study used are adequate for Th2, U2, U4, Te1, Te3 and Te5.

## Contents

1. Six dimensions of trustworthy synthetic data
2. Metric families and their pitfalls
3. Mapping dimensions to SynTRUST measures
4. A minimal and a strong evaluation design

## 1. Six dimensions of trustworthy synthetic data

Building on SynTRUST, Osuala et al. define trustworthy synthetic data along six dimensions (Osuala R, et al. Simulating dynamic tumor contrast enhancement in breast MRI using conditional generative adversarial networks. *J Med Imaging* 2025;12(S2):S22014; arXiv 2409.18872):

| Dimension | Meaning (condensed) |
|---|---|
| **Fidelity** | Realism and quality: synthetic data replicate the features, shapes, textures and statistics of real data |
| **Diversity** | The full range of real variability is covered: intensities, textures, structures, pathologies, anatomies, viewpoints, domains |
| **Condition adherence** | Outputs reflect the conditions set at synthesis: labels, attributes, masks, input images, contextual variables |
| **Utility** | Practical value for the intended purpose (training, validation, domain translation, augmentation), often measured by impact on a task or by ablation |
| **Privacy** | Confidential or identifying information of patients is not revealed while useful characteristics are kept |
| **Fairness** | Subgroups are represented in a balanced or intended way; synthesis does not create or reinforce bias in downstream use |

## 2. Metric families and their pitfalls

| Family | Examples | Dimension | Pitfalls to flag |
|---|---|---|---|
| Distribution distance, generic features | FID, KID, Inception Score | Fidelity (+ some diversity) | ImageNet features may not capture medical anatomy; biased at small sample sizes; not comparable across preprocessing or sample counts; a single number cannot separate fidelity from diversity |
| Distribution distance, medical features | FID with RadImageNet features; **Fréchet Radiomic Distance (FRD)** on standardised radiomic features (Konz, Osuala et al., *Medical Image Analysis* 2026) | Fidelity, domain shift | Feature-extractor and normalisation choices must be fixed and reported; FRD is interpretable per feature |
| Paired, reference-based | MSE, MAE, PSNR, SSIM, MS-SSIM, LPIPS | Fidelity and condition adherence in translation with ground truth | Only valid when a real counterpart exists; pixel metrics reward blur |
| Precision/recall-style | Improved precision and recall, density and coverage | Fidelity vs diversity separately | Sensitive to feature space, k and outliers; known failure modes, so report settings |
| Diversity and mode collapse | Real vs synthetic embeddings (t-SNE, UMAP), intra-set MS-SSIM, coverage, nearest-neighbour inspection | Diversity (U4) | Visual embeddings are qualitative; pair them with a quantitative score |
| Condition adherence | Classifier accuracy on generated samples per condition; segmentation overlap with conditioning masks; attribute predictors | Condition adherence (Te1) | The checking model must be independent of the generator and validated on real data |
| Downstream utility | Train on synthetic, test on real; real + synthetic augmentation vs real only; data-scarcity curves; cross-domain tests | Utility (U1, Th7, Th8, S4, S5) | Need a fair real-only baseline, repeated runs and a held-out real test set |
| Quality–utility relation | Correlation of FID or FRD (or adversarial loss) with downstream metrics across checkpoints or models | U2 | Without this, quality metrics are disconnected from usefulness |
| Expert assessment | Visual Turing tests, Likert ratings, clinician reader studies | Fidelity, utility (U3) | Report reader numbers, expertise, blinding, agreement |
| Hallucination | Lesion detectors or segmenters on outputs vs inputs; expert review of added or removed findings | Te3 | Especially needed for translation and denoising, where distribution-matching losses can add or remove pathology |
| Privacy | Nearest-neighbour distance to training samples, memorisation and copy detection, membership inference, re-identification or attribute inference, reconstruction attacks; differential privacy with stated ε | Privacy (Te5) | "Synthetic means anonymous" is a claim, not a test |
| Fairness | Subgroup composition of synthetic data; downstream fairness metrics (equalised odds, TPR gap) with vs without synthesis | Fairness (Te2, Te4) | Requires subgroup attributes for real test data |

Composite scores such as the Scaled Aggregate Measure (SAMe), which min-max scales and averages several metrics (eg, SSIM, MSE, MAE, FID with ImageNet and RadImageNet features), can help with checkpoint selection, but report the components too. A recent position paper argues that all current generative fidelity and diversity metrics have flaws (Räisä, van Breugel and van der Schaar, 2025), which is one more reason SynTRUST asks for multiple metrics (Th2) and links them to downstream utility (U2).

## 3. Mapping dimensions to SynTRUST measures

| Dimension | SynTRUST measures that evidence it |
|---|---|
| Fidelity | Th2, U2, U3 |
| Diversity | U4, S2 |
| Condition adherence | Te1 |
| Utility | U1, U2, Th7, Th8, S4, S5 |
| Privacy | Te5 |
| Fairness | Te2, Te4 |

Thoroughness (Th1, Th3–Th6), reproducibility (R1–R4) and scalability across data (S1–S3) cut across all dimensions.

## 4. A minimal and a strong evaluation design

**Minimum to meet all essential measures:** a patient-level held-out real test set with at least 30 patients and 100 images (Th1); two or more standardised metrics (Th2); full design reporting (R1); at least one community-defined clinical task (U1); a downstream task with a real-only baseline is the safest design, and for translation studies the translation itself, compared with ground truth, was accepted; real, representative clinical data (S1); a condition adherence test appropriate to the model (Te1).

**Strong design (adds the desirable and recommended measures):** 3 or more seeds or 5-fold cross-validation with mean and SD (Th3); closest state-of-the-art baselines under equal conditions (Th4); a stratified, heterogeneous, leakage-free test set (Th5) with significance testing (Th6); ablations of generator components and of synthetic data in the downstream model (Th7); training-size curves (Th8); public evaluation data, code and weights (R2–R4); a quality–utility correlation analysis, eg, FRD or FID vs downstream Dice across checkpoints (U2); a blinded clinician reader study (U3); a diversity and mode-collapse analysis (U4); two or more datasets or modalities (S2) with per-centre results (S3), two or more downstream tasks or models (S4) and simulated shift experiments (S5); a subgroup bias analysis (Te2), hallucination tests (Te3), fairness with vs without synthesis (Te4), and memorisation and membership-inference tests (Te5).

If the user has the FRD plugin, it can compute FRD between real and synthetic sets, rank the radiomic features that differ most, and flag out-of-domain synthetic images. These support Th2, U2, U4 and S3.
