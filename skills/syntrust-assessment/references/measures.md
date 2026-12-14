# The 26 SynTRUST measures: definitions, judging rules and calibration

Source: Osuala R, Kushibar K, Garrucho L, Linardos A, Szafranowska Z, Klein S, Glocker B, Diaz O, Lekadir K. Data synthesis and adversarial networks: A review and meta-analysis in cancer imaging. *Medical Image Analysis* 2023;84:102704. arXiv 2107.09543. Open access under a Creative Commons Attribution licence.

Principle names, IDs, ratings and definitions are reproduced from the paper's Table 7. Everything under "How to judge", "Calibration" and "Beyond imaging" is this skill's operational guidance: it is grounded in the paper's meta-analysis (section 5.3) and in the authors' per-study rating notes (comments in the arXiv v2 LaTeX source, paraphrased in `calibration-examples.md`) where indicated, and otherwise an interpretation that must not be presented as part of the original framework.

## Contents

1. Framework at a glance
2. Rating scale and status values
3. Thoroughness (Th1–Th8)
4. Reproducibility (R1–R4)
5. Usefulness (U1–U4)
6. Scalability (S1–S5)
7. Tenability (Te1–Te5)
8. Facts that are easy to get wrong

## 1. Framework at a glance

SynTRUST (Synthesis Study Trustworthiness Test) is a principled set of measures to assess the trustworthiness and validity of studies proposing **generative models, synthetic data, or adversarial training methods** in medical and cancer imaging. It rests on five principles:

1. **Thoroughness** of experimental design and validation — *validity of experiments*
2. **Reproducibility** and transparency of results, data, models and implementation — *transparency of study*
3. **Usefulness** and versatility of the synthesis method, model and generated data — *versatility of synthesis method*
4. **Scalability** and transferability of the methodology and results across clinical domains — *transferability of methodology*
5. **Tenability**: acceptability and reliability of the properties of the model and its synthetic data — *acceptability of trained model*

| Rating | Meaning | Measures |
|---|---|---|
| 1 Essential | Highest importance | Th1, Th2, R1, U1, S1, Te1 (6) |
| 2 Desirable | | Th3, Th4, Th5, R2, R3, U2, S2, Te2 (8) |
| 3 Recommended | Recommended additions | Th6, Th7, Th8, R4, U3, U4, S3, S4, S5, Te3, Te4, Te5 (12) |

How it was derived (paper section 5.2): observing evaluation practice in 164 cancer imaging papers; asking whether each study's conclusion is generally applicable and scientifically sound; identifying why not; suggesting additional validation; grouping the suggestions into 26 measures under 5 principles; refining them to complement and extend the FUTURE-AI imaging recommendations; and rating each measure 1–3 by its estimated impact on trustworthiness.

The authors present SynTRUST both as a **study evaluation tool** and as a **guideline for designing future synthesis studies**.

## 2. Rating scale and status values

The paper's meta-analysis scored the 14 essential and desirable measures as positive or negative for each study. This skill uses a finer status that collapses to the paper's binary when needed:

| Status | Use when | Binary (paper-comparable) |
|---|---|---|
| **Met** | The study clearly fulfils the definition | Positive |
| **Partially met** | Part of the definition is fulfilled (name what is missing) | Negative |
| **Not met** | The study shows it was not done, or does something that fails the definition | Negative |
| **Not reported** | No information either way | Negative |
| **Not applicable** | The measure cannot apply to this study type, with a reason | Excluded |

Every Met or Partially met needs a location and short quote or paraphrase as evidence.

## 3. Thoroughness: validity of experiments

### Th1 — Minimum test set size (Essential)
**Definition:** Representative test set size should allow confident conclusions (eg, >30 cases, >100 images, >=20% of training data).
- **How to judge:** count distinct *patients (cases)* and *images* across **all** held-out data the study's claims are tested on, added up over its test sets and folds. The patient count is the binding criterion: the paper failed studies with more than 100 test images but fewer than 30 patients in total.
  - *Add up across test sets and folds.* The authors rated positive two separate test sets of 18 and 21 subjects (39 in total), and 5-fold cross-validation whose folds of 16–17 patients sum to more than 30. They rated negative three tasks with 8, 4 and unreported test patients, and a study of 18 subjects in total even though every subject was tested by leave-one-out.
  - *Count volumes as cases for 3D data:* 41 MRI volumes of 41 patients tested across folds was positive.
  - *When patients are not reported* (common for public image-level datasets such as dermoscopy or collections of image patches), the authors accepted a test split of about 20% of the data with well over 100 images. A share slightly under 20% still passed when the absolute test set was clearly large. The 20% figure never rescues a test set with fewer than 30 known patients.
- **Calibration:** 3 of 16 studies failed Th1, all because fewer than 30 test patients in total. The 30-case threshold follows the central-limit-theorem rule of thumb. The paper acknowledges this can be hard for pioneering clinical tasks (eg, tumour growth prediction) and still scores it as not met.
- **Evidence cues:** dataset and split tables, "test set comprised…", per-patient vs per-slice counts.

### Th2 — Multi-metric reporting (Essential)
**Definition:** Multiple standardised metrics (eg, FID, SSIM, downstream task metric) evaluate the synthesis method (eg, >=2).
- **How to judge:** at least two standardised metrics that evaluate the *synthesis or adversarial method*. They can be image-quality metrics and/or downstream metrics. Custom, unvalidated scores do not count as standardised.
  - *Count metric families, not numbers.* Points on one curve and the summary of that curve are one metric: the one failure reported detection sensitivity at several false-positive rates and their average (the CPM score), which the authors counted as a single metric. Metrics that answer different questions count separately: PSNR and SSIM; Dice and Hausdorff distance; AUC and sensitivity; precision, recall and F1 with fairness gaps; image metrics with a downstream metric or a reader score.
- **Calibration:** 15 of 16 met it.

### Th3 — Multiple result validation runs (Desirable)
**Definition:** Mean and variance over multiple runs to be reported for all metrics (eg, >=3 random seeds, or >=5-fold cross-validation).
- **How to judge:** mean and spread (SD, CI) across repeated runs or folds for the reported metrics. The numbers in the definition are indicative ("eg"): the authors rated positive a study using 2-fold cross-validation with fixed folds across all experiments and repeated baseline runs. What clearly fails is a single static train/test split with no repetition, even with a large test set. Spread across *images* within one run is not spread across runs. Error bars whose meaning the paper does not state (runs, folds or test cases) are Partially met at most; say what needs clarifying.
- **Calibration:** 8 of 16 failed, mostly because of a single static split.

### Th4 — Fair baseline comparison (Desirable)
**Definition:** Fairest-possible comparison with closest-possible generative/adversarial/downstream task model baseline.
- **How to judge:** Met when the study compares against at least one fair, closely matched baseline under the same data, splits and preprocessing. The closest baseline can be the same downstream model trained without the intervention, or the closest prior generative or adversarial method. Missing comparisons with further published methods are worth recommending but do not by themselves fail Th4. Not met: no baseline, only numbers copied from papers using other data, or baselines on different datasets.
- **Calibration:** 15 of 16 met it, so the authors applied this leniently. The one failure compared its FID only with models trained on other datasets. In blind tests, raters who demanded comparisons with every relevant published method disagreed with the authors.

### Th5 — Principled benchmark definition (Desirable)
**Definition:** Systematic construction of heterogeneous (patients, pathologies, acquisitions) test set(s), without data leaking.
- **How to judge:** two parts, both needed: (a) no leakage (patient-level splits; no slices or augmentations of the same patient across splits; synthetic data never derived from test patients); (b) a test set built by a **described, deliberate procedure** rather than a random or unstated one.
  - *What the authors accepted for (b):* selection by stated criteria (eg, a fixed number of curated, artefact-free slices per subject); a purpose-built benchmark sampled to a target distribution or enriched for hard cases; test cases grouped or stratified by pathology, class, modality or site; cross-validation folds stratified by pathology; and exhaustive patient-level leave-one-out testing.
  - *What failed (b):* random splits, plain k-fold cross-validation with no stratification, and test sets whose construction the paper does not describe.
  - Covering heterogeneity in patients, pathologies *and* acquisitions makes Met stronger and is the ideal to recommend, but the authors did not require all three. If curation removed hard or artefact-laden cases, Th5 can still be Met; say that it narrows what the results show (and note it under S1).
- **Calibration:** 9 of 16 failed. Studies usually avoided leakage but split randomly or did not say how the test set was built, so leakage-free alone is Partially met.

### Th6 — Statistical significance testing (Recommended)
**Definition:** Validation that reported performance variation and improvements are statistically significant.
- **How to judge:** appropriate tests or confidence intervals for the claimed improvements (paired tests across patients or folds, bootstrap CIs), ideally with multiple-comparison handling.

### Th7 — Ablation study of key components (Recommended)
**Definition:** Testing removal of both downstream and generative model parts for insight on impact.
- **How to judge:** ablations of the generative or adversarial components (losses, modules, conditioning) *and* of their contribution to the downstream task (eg, training with vs without synthetic data).

### Th8 — Effect of varying training set sizes (Recommended)
**Definition:** Testing data scarcity impact by systematically reducing downstream and generative model training data.
- **How to judge:** experiments with several training-set fractions for the generator and/or the downstream model (eg, 10%, 25%, 50%, 100%), showing when synthesis helps.

## 4. Reproducibility: transparency of study

### R1 — Detailed reporting of design decisions (Essential)
**Definition:** Study design and experiments are defined and reported with rationales and attention to detail.
- **How to judge:** architecture, losses, hyperparameters, training schedule, preprocessing, data selection, and the reasons for key choices, in enough detail to re-implement.
- **Calibration:** all 16 met it; this is a low bar for well-published studies, so fail it only when key details are missing.

### R2 — Public availability of dataset (Desirable)
**Definition:** At least one reported evaluation dataset is publicly accessible allowing repetition of experiments.
- **How to judge:** at least one dataset that the reported experiments rely on, ideally an evaluation dataset, is public (open or registered access such as TCIA, a challenge dataset, or controlled-access repositories with a defined application process). "Available on reasonable request" does not count.
  - A public *source* cohort is enough even if the study's exact case list, split or new annotations are not released: the authors credited a study whose benchmark was drawn from a public screening cohort and which also used a public challenge dataset. Recommend releasing case lists and labels, but do not fail R2 for their absence.
- **Calibration:** 7 of 16 failed, mainly private hospital data.

### R3 — Public availability of software code (Desirable)
**Definition:** Source code is shared in publicly accessible repository providing method implementation, ideally with documentation.
- **How to judge:** a working public repository containing the method implementation. Code on request or broken links do not count. A promise in the paper ("will be made publicly available at …") counts only if you can verify the code is public now; if you cannot check, mark it Not reported (unverified) and say so.
  - The authors failed studies whose only link pointed to someone else's baseline, or to a repository that did not contain the method. They credited one study whose paper linked the group's code collection; if your check of such a collection does not find the method, rate ✗ and flag that the authors' rating may differ.
- **Calibration:** 11 of 16 failed.

### R4 — Public availability of model weights (Recommended)
**Definition:** Sharing of model weights for reusing the trained model for faster and sustainable reproducing of experiments.
- **How to judge:** trained weights publicly available (repository release, model zoo such as medigan or Hugging Face, Zenodo), ideally with licence and usage instructions.

## 5. Usefulness: versatility of synthesis method

### U1 — Synthesis method usability testing (Essential)
**Definition:** Solid generative/adversarial model usefulness evaluation on at least one community-defined (downstream) clinical task.
- **How to judge:** Met when the method is evaluated, with task-appropriate metrics, on a recognised task that serves a clinical need. Two kinds count:
  - *A downstream task* the synthetic data or adversarial training feeds: segmentation, detection, classification, registration and so on. For adversarial training methods, the clinical task the method improves counts.
  - *The image-to-image task itself*, when it is an established clinical problem and outputs are compared with ground truth: missing-contrast or cross-modality synthesis, denoising, motion or artefact correction, dose prediction, tumour-growth prediction. The authors rated studies of contrast synthesis and of PET denoising and MR motion correction positive on U1 without any further downstream task.
  - *Not met:* only generic generation or representation quality is evaluated (FID, realism ratings, latent-space analyses), with no clinical task at all. This was the one failure: a representation-learning GAN for pathology.
  - A downstream task beyond the translation (eg, segmenting on synthesised contrasts) is a strong recommendation for translation studies. Record its absence under U2, S4 and the implications, not as a U1 failure, to stay consistent with the authors' ratings.
- **Calibration:** 15 of 16 met it.

### U2 — Quantitative quality measurement (Desirable)
**Definition:** Assessment of synthetic data quality (eg, via FID) or adversarial loss and their correlation with downstream task metrics.
- **How to judge:** Met needs (a) a quantitative assessment of synthetic-data quality, or of the adversarial loss or discriminator behaviour, **and** (b) a measure of usefulness for a clinical task (U1) on the same outputs or runs, **presented so that their relation can be judged**: a computed correlation, one plotted against the other across checkpoints, models or settings, or the two shown side by side. The authors' ratings follow this pattern across all 16 studies:
  - *Rated positive:* discriminator accuracy tracked against segmentation Dice across adaptation settings; a critic's predicted fairness correlated with measured fairness; translation error plotted against a downstream classifier's results; the discriminator losses shown next to the task (L1) loss over training, with a visible relation; and six image metrics reported with a radiologist study of the same translated outputs.
  - *Rated negative:* similarity metrics alone (eg, PSNR and SSIM) with nothing else to relate them to; downstream results with no separate quality assessment; quality and task results from separate experiments; loss ablations without any analysis of the adversarial loss; and no clinical task at all (then there is nothing to relate quality to, even with FID and an observer study).
  - The adversarial loss itself need not be plotted for adversarial-training studies: relating the adversary's behaviour (discriminator accuracy, critic predictions) to downstream results is enough.
  - Side-by-side displays are the lenient end of what the authors accepted. When you rate one as Met, say so, and recommend an explicit correlation analysis.
- **Calibration:** 11 of 16 failed because the relation between quality and downstream performance was not analysed.
- **Why it matters:** the paper notes that adversarial loss is often not interpretable as fidelity, diversity or condition adherence, so quality must be measured and linked to utility explicitly.

### U3 — Qualitative quality measurement (Recommended)
**Definition:** Observer study with clinicians to assess synthesis model output on realism, utility, quality, and diversity.
- **How to judge:** a reader or observer study with clinicians (eg, visual Turing test, Likert ratings of realism or diagnostic quality), ideally blinded with several readers and agreement statistics. Authors' own visual inspection does not count.

### U4 — Mode collapse analysis (Recommended)
**Definition:** Diversity of generative model modes is analysed (eg, via visual inspection and t-sne of synthetic and real distributions).
- **How to judge:** an explicit diversity or coverage analysis: embeddings (t-SNE, UMAP) of real vs synthetic, recall or coverage metrics, intra-set similarity (eg, MS-SSIM), nearest-neighbour inspection. For adversarial training without generation, usually Not applicable.

## 6. Scalability: transferability of methodology

### S1 — Real-world representing data (Essential)
**Definition:** Evaluation on cases and samples highly representative of medically-relevant real-world clinical data.
- **How to judge:** evaluation on real clinical data representative of the target use (not toy data, phantoms only or heavily filtered convenience subsets).
- **Calibration:** all 16 met it.

### S2 — Multi-dataset evaluation (Desirable)
**Definition:** Evaluation of generative model on multiple datasets/modalities demonstrating scalability, ideally for different organs.
- **How to judge:** at least two independent datasets or modalities; Met is stronger when organs or clinical domains also differ.
- **Calibration:** 7 of 16 failed (single dataset and single modality).

### S3 — Multi-centre evaluation (Recommended)
**Definition:** Evaluation of generative model per centre showing generalisability across centre-specific variations.
- **How to judge:** results reported *per centre* (or per scanner or vendor), not just pooled multi-centre data.

### S4 — Multi-downstream task evaluation (Recommended)
**Definition:** Evaluate generative model versatility via test with multiple downstream models and tasks (eg, segmentation, classification).
- **How to judge:** at least two downstream tasks, or several downstream architectures for one task.

### S5 — Downstream task robustness evaluation (Recommended)
**Definition:** Performance variation test for simulated train and test acquisition, manifestation, population, annotation, prevalence shifts.
- **How to judge:** experiments that simulate or exploit shifts between training and test data (scanner or protocol, disease manifestation, population, label noise or annotation style, prevalence) and report the downstream effect.

## 7. Tenability: acceptability of trained model

### Te1 — Condition adherence testing (Essential)
**Definition:** Test of preciseness and reliability of presence of (input) conditions in the (synthetic) data (eg, via classification).
- **How to judge:** for conditional models, evidence that generated data actually show the requested condition (class, lesion, mask, attribute, target modality or contrast), eg, with a classifier, segmentation overlap with the conditioning mask, or paired metrics against ground truth in translation. *Interpretation for other study types:* for unconditional generators, whether outputs are verified to belong to the intended class or domain; for adversarial training (domain adaptation, bias-free representations), whether the property the adversary should enforce (domain invariance, removal of a protected attribute) is verified.
- **Calibration:** all 16 met it.

### Te2 — Bias awareness analysis (Desirable)
**Definition:** Discussion and analysis how bias from dataset (eg, age, gender, ethnicity, in/exclusion criteria) transfers into model.
- **How to judge:** an analysis of dataset bias and its transfer into the generator or downstream model: dataset statistics by subgroup, performance shifts on subgroups, effects of inclusion and exclusion criteria. A generic limitation sentence is Partially met at most.
  - The authors looked for bias tied to patients or data selection (age, sex, ethnicity, skin type, sites, inclusion and exclusion criteria). They did not credit an analysis of class prevalence alone (eg, varying the share of healthy and diseased images in training), even a central one; rate it Partially met and recommend a patient-attribute analysis.
- **Calibration:** 15 of 16 failed; the most neglected desirable measure.

### Te3 — Model hallucination tendency analysis (Recommended)
**Definition:** Analysis of undesired removal/addition of features such as artifacts or tumours (eg, via inspection or classification).
- **How to judge:** a deliberate test for hallucinated or removed findings (eg, tumours erased or added in translation, artefacts introduced), by expert inspection, lesion detectors or classifiers. Background: distribution-matching losses can hallucinate features in medical image translation (Cohen et al., MICCAI 2018, one of the paper's rated studies).

### Te4 — Fairness variation testing (Recommended)
**Definition:** Change in fairness is measured for generative/adversarial model intervention (eg, via equalised odds in downstream task).
- **How to judge:** subgroup fairness of the downstream model measured with and without the generative or adversarial intervention (eg, equalised odds, TPR gap).

### Te5 — Privacy preservation testing (Recommended)
**Definition:** Investigation of patient-identifying feature leakage and training data reconstruction risk given generative model (output).
- **How to judge:** empirical tests for memorisation and leakage: nearest-neighbour search of synthetic samples against training data, membership inference, re-identification or attribute inference, reconstruction attacks; or formal guarantees (differential privacy with stated ε) plus empirical checks. A claim that "synthetic data is anonymous" is Not met.

## 8. Facts that are easy to get wrong

- 26 measures: Th 8, R 4, U 4, S 5, Te 5. Essential 6, desirable 8, recommended 12. The acronym spells T-R-U-S-T.
- The paper's meta-analysis scored only the 14 essential and desirable measures, positive or negative, on 16 representative studies. The 12 recommended measures were left for further studies.
- Results: 11 of 16 studies met all essential measures; the other 5 missed exactly one (Th1 in 3 cases, Th2 in 1, U1 in 1). Desirable failures: Th3 8, Th4 1, Th5 9, R2 7, R3 11, U2 11, S2 7, Te2 15.
- Scope is wider than GAN image generation: the rated studies include adversarial domain adaptation, adversarially learned bias-free representations, adversarial-example augmentation, adversarial anomaly detection, federated and differentially private synthesis, denoising and correction, dose prediction, and a metric for hallucinated features.
- SynTRUST defines no weighted overall score. Report counts per rating tier.
