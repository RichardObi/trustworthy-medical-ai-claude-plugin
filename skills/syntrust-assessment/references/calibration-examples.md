# Calibration: the 16 studies rated in the SynTRUST paper

Use this file to calibrate how strictly to apply the essential and desirable measures. These are the authors' own ratings from the meta-analysis (Osuala et al., *Medical Image Analysis* 2023;84:102704, Tables 8 and 9). The 16 studies were chosen as particularly promising solutions to cancer imaging challenges, with generally applicable methods and promising results, and most were well cited.

✓ = positive evaluation, ✗ = negative evaluation. Essential measures: Th1, Th2, R1, U1, S1, Te1. Desirable: Th3, Th4, Th5, R2, R3, U2, S2, Te2. Recommended measures were not rated in the paper.

| # | Study | Challenge → solution | Th1 | Th2 | R1 | U1 | S1 | Te1 | Th3 | Th4 | Th5 | R2 | R3 | U2 | S2 | Te2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Li X, et al. Estimating and improving fairness with adversarial learning. arXiv 2103.04243, 2021 | Imbalanced/biased data → Adversarially-trained bias-free representations | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✗ | ✓ |
| 2 | Yurt M, et al. mustGAN: multi-stream generative adversarial networks for MR image synthesis. arXiv 1909.11504, 2019 | Dataset shifts → Multi-modal image translation | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ |
| 3 | Cohen JP, Luck M, Honari S. Distribution matching losses can hallucinate features in medical image translation. MICCAI 2018 (with the MIDL 2018 abstract "How to cure cancer (in images) with unpaired image translation") | Uncertain synthetic data usability → Feature hallucination evaluation metric | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ | ✗ |
| 4 | Armanious K, et al. MedGAN: medical image translation using GANs. Comput Med Imaging Graph 2020 | Uncurated data → Generative image correction and denoising model | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ | ✓ | ✓ | ✗ |
| 5 | Chang Q, et al. Synthetic learning: learn from distributed asynchronized discriminator GAN without sharing medical image data. CVPR 2020; and Multi-modal AsynDGAN, arXiv 2012.08604 | Privacy risks in data sharing → Federated (differentially private) image synthesis | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✓ | ✗ | ✓ | ✗ |
| 6 | Liu S, et al. No surprises: training robust lung nodule detection for low-dose CT scans by augmenting with adversarial attacks. IEEE Trans Med Imaging 2020 | Adversarial attacks and defences → Adversarial example-based augmentation | ✓ | ✗ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ | ✗ |
| 7 | Hu X, et al. Coarse-to-fine adversarial networks and zone-based uncertainty analysis for NK/T-cell lymphoma segmentation in CT/PET images. IEEE J Biomed Health Inform 2020 | Costly human annotation → Uncertainty-aware annotation generation | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| 8 | Kamnitsas K, et al. Unsupervised domain adaptation in brain lesion segmentation with adversarial networks. IPMI 2017 | Weak domain generalisation → Adversarially-trained cross-domain segmentation | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ |
| 9 | Xiao X, et al. Radiomics-guided GAN for segmentation of liver tumor without contrast agents. MICCAI 2019 | Extracted feature variation → Discriminator learning radiomics correlations | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 10 | Sarker MMK, et al. MobileGAN: skin lesion segmentation using a lightweight generative adversarial network. arXiv 1907.00856, 2019 | Intra/inter-observer variability → Observer averaging via mask discriminator | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✓ | ✗ | ✗ | ✓ | ✗ |
| 11 | Zhao J, et al. Tripartite-GAN: synthesizing liver contrast-enhanced MRI to improve tumor detection. Medical Image Analysis 2020 | Radiologists' high error rate → Detection-improving synthetic data augmentation | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 12 | Kuang Y, et al. Unsupervised multi-discriminator generative adversarial network for lung nodule malignancy classification. IEEE Access 2020 | Intra/inter-tumour heterogeneity → Adversarially-trained anomaly detection | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| 13 | Quiros AC, Murray-Smith R, Yuan K. PathologyGAN: learning deep representations of cancer tissue. arXiv 1907.02644, 2019 | Uncertain tumour profiles → Adversarially-trained representation comparison | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ |
| 14 | Kapil A, et al. Deep semi supervised generative learning for automated tumor proportion scoring on NSCLC tissue needle biopsies. Sci Rep 2018 | Unknown treatment response → Semi-supervised treatment biomarker quantification | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| 15 | Kearney V, et al. DoseGAN: a generative adversarial network for synthetic dose prediction using attention-gated discrimination and generation. Sci Rep 2020 | Unknown treatment dose → Synthesis of volumetric dosimetry images | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| 16 | Elazab A, et al. GP-GAN: brain tumor growth prediction using stacked 3D generative adversarial networks from longitudinal MR images. Neural Networks 2020 | Uncertain disease progression → Tumour progression image generation | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ | ✗ |

## What the authors concluded

- **Essential measures** were mostly met: 11 of 16 studies met all six; the other five each missed one (Th1 three times, Th2 once, U1 once). The authors read this as technical maturity of adversarial and synthesis methods in cancer imaging.
- **Desirable measures** were much more variable, showing weaker trustworthiness in nuanced aspects. Failures: Th3 8, Th4 1, Th5 9, R2 7, R3 11, U2 11, S2 7, Te2 15.
- The authors highlight two systemic gaps: limited sharing of data and code, and an almost universal absence of bias and fairness analysis.

## Lessons for strictness (from the paper's explanations)

| Measure | What made studies fail |
|---|---|
| Th1 | Fewer than 30 test patients in total, even with more than 100 test images or a test share above 20%. Patient count matters, even for hard-to-source tasks such as tumour growth prediction. Patients were added up across test sets and folds before applying the threshold. |
| Th3 | A single static train/test split; no seeds or folds with mean and SD. (Positive example: 2-fold cross-validation with the same folds in every experiment and repeated baseline runs.) |
| Th1 (positive) | 3D studies were judged by volumes and patients: 41 MRI volumes tested across folds was enough. |
| R3 (positive) | A paper promising code at a stated location was rated positive, presumably because the group's software is public; verify such promises rather than accepting or dismissing them. |
| Th5 | Leakage was usually avoided (no patient in both sets), but the test set was split randomly, by plain k-fold, or by a procedure the paper did not describe. |
| R2 | Evaluation data were private hospital data, or the task was too specific for public datasets. |
| R3 | No public code repository. |
| U2 | Quality and usefulness were not both measured on the same runs and shown together (no correlation, plot or side-by-side display), or there was no clinical task to relate quality to. |
| S2 | A single dataset and a single modality. |
| Te2 | No analysis of bias transferring from the training data into the model: no subgroup statistics, no subgroup performance shifts, no review of inclusion and exclusion criteria. |
| U1 | The one failure evaluated learned representations without any clinical task. Translation, denoising and motion-correction studies passed on the translation task itself. |

## Why the authors decided the close calls

Source: the authors' rating notes for each study, kept as comments in the LaTeX source of arXiv 2107.09543v2. They are not part of the published article; the wording below is a paraphrase.

| # | Study | Reasons behind the close calls |
|---|---|---|
| 1 | Li 2021 | Th1 ✓: about 20% of a public dermoscopy dataset. Th4 ✓: the same classifier without the intervention is a fair baseline when no other obvious one exists. Th5 ✗: random test set that does not mirror the real age, sex or skin-type distribution. U2 ✓: predicted fairness correlated with measured fairness; adversarial-loss analysis would be too much to ask. Te2 ✓: bias was the paper's subject. |
| 2 | Yurt 2019 (mustGAN) | Th1 ✓: 18 and 21 test subjects, more than 30 in total. U1 ✓: contrast synthesis is a clinically motivated task. Th5 ✓: sequential subject selection plus a stated slice-selection rule (about 100 artefact-free axial slices per subject). R3 ✓: the journal version links the group's code collection. U2 ✗: PSNR and SSIM not related to anything else. Th3 ✗: one seed. *Caveat found in testing:* in December 2026 that collection listed the baseline toolbox but no mustGAN code; a rater who checks can defensibly rate R3 ✗. |
| 3 | Cohen 2018 | Th1 ✓: 300 test images of 1,400. U1 ✓: tumour presence classification, though of limited clinical use. U2 ✓: translation error plotted against the downstream classifier's results. Th5 ✗: test set construction not described. Te2 ✗: class balance (healthy vs tumour) was analysed, but not age, sex or other patient biases. *Caveat found in testing:* the experiments use the simulated BRATS2013 subset, and the released code holds out 20 simulated subjects; a rater who checks this can defensibly rate Th1 and S1 ✗. Flag it rather than silently matching. |
| 4 | Armanious 2020 (MedGAN) | Th1 ✗ (a hard call): too few test patients in two tasks and no test set reported for the third. U1 ✓: denoising and motion correction are clinical tasks. U2 ✓: six image metrics plus a radiologist study of the same outputs. R3 ✗: the linked repository does not contain the code. |
| 5 | Chang 2020 | Th1 ✓: the test share is 19% of training but large enough to support conclusions. U2 ✗: only downstream results and distributions, no separate quality assessment. S2 ✓: histopathology and radiology. |
| 6 | Liu 2020 | Th1 ✓: purpose-built test benchmarks. Th2 ✗: one downstream metric (sensitivity at false-positive rates). Th5 ✓: principled construction of a challenging benchmark. R2 ✓: one dataset is public. R3 ✗: the only link is to another group's baseline. U2 ✗: no fidelity or diversity assessment. |
| 7 | Hu 2020 | Th1 ✓: 5-fold cross-validation, folds of 16–17 patients summing to more than 30. Th5 ✗: no dedicated benchmark, probably because the dataset is small. S2 ✓: one dataset but two modalities (PET and CT). U2 ✗: adversarial loss not analysed. |
| 8 | Kamnitsas 2017 | Th1 ✓: 41 and more than 60 test cases. Th5 ✓: test sets built by modality. U2 ✓: adversarial (discriminator) behaviour related to segmentation Dice. |
| 9 | Xiao 2019 | Th3 ✓: 10-fold cross-validation. Th5 ✗: plain cross-validation, no deliberate case selection. S2 ✗: several MRI sequences, but no separate results. |
| 10 | Sarker 2019 (MobileGAN) | Th1 ✓: 20% split with enough images. U2 ✗: loss ablations are not a correlation analysis of the adversarial loss. |
| 11 | Zhao 2020 | Th5 ✓: cross-validation folds grouped by pathology. S2 ✗: one dataset with two pathologies and two acquisitions. |
| 12 | Kuang 2020 | Th5 ✓: nodules systematically extracted and grouped into benign, uncertain and malignant. U2 ✗: synthetic data not assessed. |
| 13 | Quiros 2019 (PathologyGAN) | U1 ✗: no clinical task evaluated. Th4 ✗: no baseline at all, understandable for a pioneering study. Th5 ✓: a constructed test set of about 62,000 processed images. (A split at the level of image patches with patient overlap, if found, is leakage under this skill's Th5 rule; flag it.) |
| 14 | Kapil 2018 | Th1 ✓: 40 test slides, more than the training set. Th5 ✗: test-set score distribution and selection criteria not given. U2 ✗: no link between synthetic data or discriminator loss and the downstream task. R3 ✗: code only on request. |
| 15 | Kearney 2020 (DoseGAN) | Th1 ✗: 15 test patients, below 20% of training. U1 ✓: dose prediction is clinically meaningful. U2 ✓: generator L1 loss (the task here) shown over epochs next to the discriminator losses, with a visible relation. |
| 16 | Elazab 2020 (GP-GAN) | Th1 ✗: 18 subjects in total despite leave-one-out. Th4 ✓: an ablated version of the cascade is acceptable when no standard baseline exists. Th5 ✓: leave-one-out tests every patient, a principled non-random scheme. U2 ✗: an L1-loss ablation is not a quality–task correlation. |

## Using these examples

- If you assess one of these 16 studies, your binary ratings for the 14 measures should match the table. If they do not, re-read the measure definition, the lessons and the authors' reasons above; disagreement is acceptable only with a clear, cited reason (eg, leakage or a missing repository that the authors did not check), and must be flagged.
- To check consistency in a batch review, rate two or three of these studies first, compare with the table, and adjust your reading before rating new studies.
- The table spans study types far beyond image generation: fairness via adversarial representations (1), translation (2, 4), metrics for hallucination (3), federated synthesis (5), adversarial robustness (6), annotation (7, 10), domain adaptation (8), radiomics-guided segmentation (9), detection augmentation (11), anomaly detection (12), representation learning (13), semi-supervised quantification (14), dose prediction (15) and disease progression (16).
