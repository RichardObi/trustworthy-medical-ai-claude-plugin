# Where SynTRUST applies, and how to adapt it beyond its original scope

## Contents

1. Original scope: study types the framework was built for
2. Who uses it, and for what
3. Adapting it beyond medical imaging
4. When not to use it

## 1. Original scope

SynTRUST was designed to assess studies proposing **generative models, synthetic data, or adversarial training methods** in medical and cancer imaging. The paper's review spans 164 publications in five challenge categories, and its 16 rated studies cover all of them. All of these are in scope without adaptation:

| Category (paper section 4) | Example study types |
|---|---|
| Data scarcity and usability | Data augmentation with synthetic images; class or rare-pathology rebalancing; cross-modality translation and dataset-shift mitigation; feature hallucination analysis; data curation, denoising and artefact correction; super-resolution and reconstruction; synthetic contrast enhancement |
| Data access and privacy | Synthetic data for sharing; federated and differentially private generative models; privacy-preserving encodings |
| Data annotation and segmentation | Adversarial segmentation; synthetic image–mask pairs; annotation generation and uncertainty; domain-adversarial adaptation; radiomics-guided GANs; observer-variability modelling with mask discriminators |
| Detection and diagnosis | Detection or classification improved by synthesis; adversarial anomaly detection; adversarial attacks and defences, including adversarial-example augmentation |
| Treatment and monitoring | Tumour profiling representations; treatment-response quantification; dose prediction; disease or tumour progression modelling |

Also in scope by the same logic: studies proposing **evaluation metrics for synthetic data** (one of the 16 rated studies is a metric for hallucinated features), **generative model zoos or libraries**, **synthetic benchmark datasets**, image-to-image harmonisation, and diffusion, normalizing-flow, VAE, VQ-VAE, transformer or autoregressive generators (the measures are architecture-agnostic even though the 2023 review focused on GANs; the paper's outlook already points to diffusion models, VQ-VAE with transformers for anomaly detection, normalizing flows for uncertainty, counterfactuals and low-dose CT reconstruction, and GANs combined with self-supervised or contrastive learning).

Closely related methods that are not adversarial or generative, such as self-training domain adaptation with pseudo-labels, can be assessed with SynTRUST as an adaptation (label it so), because they raise the same validation questions.

## 2. Who uses it, and for what

| User | Use |
|---|---|
| Authors and PhD students | Design a synthesis study's evaluation before running experiments; self-check before submission; write the limitations section honestly |
| Peer reviewers and editors | Structured review of synthesis and adversarial papers; consistent major and minor comments |
| Systematic reviewers and meta-analysts | A codebook for rating many studies comparably (the paper's own use) |
| Challenge and benchmark organisers | Define evaluation protocols that satisfy Th1, Th2, Th5, S3 and Te1 by design |
| Model zoo and dataset maintainers | Audit what a released generative model or synthetic dataset documents and enables (R1–R4, Te1, Te5) |
| Clinical AI teams | Decide whether a published synthesis method is trustworthy enough to adopt in their pipeline; pair with FUTURE-AI for the clinical tool |
| Funders and supervisors | Check that proposed synthesis work plans adequate validation |
| Teachers | Teach evaluation rigour for generative models with concrete measures |

## 3. Adapting it beyond medical imaging

SynTRUST's principles transfer to synthetic **tabular EHR, time series and signals (ECG, EEG), clinical text, omics, video and multimodal health data**, and to **simulation and in silico trial** studies. When you adapt it, say so explicitly ("SynTRUST measures adapted to synthetic tabular data") and keep the IDs, so results stay traceable to the original framework. Suggested readings:

| Measure | Imaging (original) | Adapted reading |
|---|---|---|
| Th1 | ≥30 patients and ≥100 images in the test set | ≥30 patients (or subjects) and enough records, segments or documents for stable estimates; prefer patient-level counts |
| Th2 | eg, FID, SSIM, downstream metric | Two or more standardised metrics for the data type (eg, marginal and joint fidelity statistics, detection or discriminator AUC, downstream utility; for text, factual consistency plus task utility) |
| Th5 | Heterogeneous patients, pathologies and acquisitions, without leakage | Heterogeneous sites, devices, coding systems and time periods; patient-level splits; no synthetic records derived from test patients |
| U1 | Community-defined clinical imaging task | Community-defined clinical prediction or analysis task (eg, a standard cohort outcome) |
| U2 | FID or adversarial loss correlated with downstream metrics | Fidelity metrics correlated with downstream utility |
| U3 | Clinician observer study on images | Clinician or domain-expert review of records, signals or texts |
| U4 | Mode collapse via t-SNE of images | Coverage of rare categories, value ranges and subgroups; detection of collapsed modes |
| S1 | Real clinical images | Real-world clinical records or signals representative of the intended use |
| S3 | Per-centre evaluation | Per-site, per-device or per-health-system evaluation |
| S5 | Simulated acquisition, manifestation, population, annotation or prevalence shifts | Simulated coding, device, population, label or prevalence shifts |
| Te1 | Conditions present in generated images | Conditioning variables (diagnosis, attributes, prompts) correctly reflected in generated records or texts |
| Te3 | Added or removed tumours or artefacts | Implausible or fabricated values, events or statements (eg, impossible lab trajectories, hallucinated findings in synthetic reports) |
| Te5 | Patient-identifying feature leakage, reconstruction risk | Membership inference, record linkage, attribute inference, distance to closest record, copy detection, differential privacy |

For language-model-generated synthetic data (synthetic notes, reports or dialogues), Te3 (hallucination) and Te5 (memorisation of training text) carry particular weight.

## 4. When not to use it

- To assess a clinical AI *tool's* lifecycle trustworthiness (fairness, usability, deployment, governance): use FUTURE-AI (`future-ai-assessment`), and use SynTRUST only for the synthesis or adversarial component.
- To check reporting completeness against a reporting guideline (TRIPOD+AI, CLAIM): those are separate checklists.
- To compute metrics: SynTRUST judges whether a study validated adequately. Computing FRD, FID or privacy tests needs code or a metric tool.
- For studies where synthesis is incidental (eg, standard flips and rotations as augmentation in a classification paper), most measures do not apply. Say so, and assess only what is relevant, if anything.
