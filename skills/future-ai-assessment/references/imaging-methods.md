# Methods for implementing FUTURE-AI in medical imaging

**Source:** Kondylakis H, Osuala R, Puig-Bosch X, Lazrak N, Diaz O, Kushibar K, et al., Lekadir K. A review of methods for trustworthy AI in medical imaging: the FUTURE-AI guidelines. *IEEE J Biomed Health Inform* 2026;30(3):2299–2315. Open access under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 licence.

This file summarises that paper's guidance in this skill's own words and points to it. It does not reproduce the paper's tables; for the full method overviews (Tables I–VII), the EU AI Act mapping (Table VIII), the regulation list (Table IX) and the prioritisation example (Table X), cite and link the paper.

## How this relates to the BMJ guideline

- **The BMJ guideline (Lekadir et al. 2025) stands on its own.** It applies to all healthcare AI (imaging, EHR, genomics, mobile health, signals, language models) and is the instrument this skill assesses against. Never require imaging methods for a non-imaging tool.
- **Kondylakis et al. explain how to implement those recommendations in medical imaging and radiology.** It comes from a separate FUTURE-AI work stream that combined expert consensus, a structured literature review and experience from EU projects (eg, PRIMAGE, ProCAncer-I, EUCAIM). The BMJ guideline says *what* to address; this paper suggests *how* to address it for images.
- **History:** an earlier imaging-specific checklist (arXiv 2109.09658, 2021; the consortium still offers it as a 54-item self-assessment) was a precursor. Through the consensus process it evolved into the 30 BMJ recommendations, so it is superseded as an assessment instrument. If a user brings answers to that older checklist, map them to the nearest BMJ recommendation and say the BMJ version is current.

## Contents

1. When and how to use this file
2. Fairness
3. Universality
4. Traceability
5. Usability
6. Robustness
7. Explainability
8. General
9. Regulation and prioritisation in imaging

## 1. When and how to use this file

Use it only when the tool works with medical images. Typical uses:

- **Gap closure:** for each unmet recommendation, suggest imaging methods that address it (cite Kondylakis et al.).
- **Planning:** turn BMJ practical steps into concrete imaging choices (standards, harmonisation, validation designs).
- **Evidence recognition:** recognise when an imaging paper's methods count as evidence for a BMJ recommendation (eg, test-retest analysis supports R3; DICOM or BI-RADS adherence supports Un2).

Judgments of status always follow the BMJ recommendation's intent (`recommendations.md`). Using a method listed here is neither necessary nor sufficient by itself.

## 2. Fairness (F1–F3)

- **Defining and tracking bias (F1):** keep a living bias-risk and mitigation log across data collection, preparation, annotation, development, evaluation and deployment. Projects such as ProCAncer-I and PRIMAGE used lightweight bias-tracking templates that record known imbalances and annotation inconsistencies alongside mitigations (eg, oversampling or synthetic augmentation of under-represented subgroups).
- **Imaging-specific bias sources:** inconsistent human labelling, segmentation and interpretation, and the hidden stratification it causes; differences in reader experience; bias introduced in harmonisation, segmentation, classification or synthetic-data pipelines; algorithmic bias from objectives or design choices; temporal bias as guidelines, practice and data drift over time.
- **Attributes to collect (F2):** a mandatory minimum set (age, sex or gender, geographic origin) in standard terminology, plus socioeconomic attributes where possible. These are often stripped during anonymisation, so plan to retain them. Also record anatomical attributes that affect performance, such as breast density in mammography.
- **Evidence it matters:** a cardiac MRI segmentation study trained on sex-balanced but ethnicity-imbalanced data showed no sex bias but significant bias against under-represented ethnic groups. Geographic disease-prevalence differences and dense breast tissue are other documented sources.
- **Evaluation and mitigation (F3):** follow standardised procedures tailored to the task, eg, a fairness toolkit (AI Fairness 360) combined with clinical review, as in PRIMAGE. Mitigation can be pre-, in- or post-processing; examples include FairDisCo (fair representations) and FairPrune (pruning-based correction). MedFAIR is a benchmark for fair medical imaging models. Interpretability methods can help locate bias sources. Collect data from all relevant acquisition types and apply FAIR data principles to trace sources and avoid duplicates (Drukker et al.).
- **Extend fairness to deployment:** check effects on different users too. AI support has been shown to help less experienced radiologists while harming experienced ones through over-reliance.
- **Known challenges:** intersectional effects (sex × race × socioeconomic status), per-site bias needing site-specific calibration, causal mechanisms of unfairness (causal Bayesian networks), and choosing among fairness criteria (observational vs causal, group vs individual).

## 3. Universality (Un1–Un4)

- **Cross-setting variation (Un1):** image-related (vendor, software version, resolution, plane or view, time intervals; eg, a mammography tool validated on mediolateral oblique and craniocaudal views but not true lateral views), workflow and operator-related (manual vs automated segmentation, inter- and intra-operator variability), and population-related (demographics, comorbidities, medications, prior surgery). The paper notes that most commercially available radiology AI products lack published evidence of efficacy.
- **Standards (Un2):** clinical ontologies (SNOMED CT, OMOP), imaging-specific resources (eg, the EIBALL biomarkers inventory), and ISO/IEC AI standards on trustworthiness and safety. Aim for a balanced set of standards that ensures quality without stifling innovation.
- **External validation (Un3):** only a small minority of medical deep-learning studies test on external data. Use open datasets (eg, TCIA, ADNI). Synthetic data can supplement external testing only after validation that it represents clinical data. A SynTRUST assessment helps here.
- **Local validity (Un4):** work with IT and PACS experts on integration; validation protocols should reflect local population, infrastructure and workflow; document positive and negative outcomes of local trials; re-validate as equipment and practice change.

## 4. Traceability (T1–T6)

- **Risk management (T1):** align with ISO 14971:2019 (medical device risk management), the NIST AI Risk Management Framework 1.0 (map, measure, manage, govern) and the EU AI Act's risk management requirements. Record risks of misdiagnosis, bias and unclear responsibility, with mitigations, and keep them updated.
- **Documentation (T2):** document data provenance, acquisition protocols, devices and timing; reference standards (PI-RADS, BI-RADS, Gleason); data quality, labelling process and stability analyses. Use Datasheets for Datasets, Model Cards or FactSheets.
- **Input and output quality control (T3):** detect input data-source shift; validate locally with representative data; test on challenging and edge cases; check consistency across institutions; monitor output-distribution shift.
- **Auditing and updating (T4):** monitor concept drift and data drift (eg, new scanners or protocols) with continuous testing and updates.
- **Logging (T5):** log usage, performance and potential misuse, to support error detection, compliance, investigation of automation bias and detection of unauthorised or unintended use.
- **Governance and safety mechanisms (T6):** out-of-distribution and anomaly detection for inputs beyond the training scope; learning-to-defer so the model hands uncertain cases to experts; interactive verification so clinicians can check predictions.
- **AI model passport:** the paper notes that no comprehensive traceability infrastructure exists yet, and recommends a passport that records development, performance, metadata, responsible team, version history, compliance, update and monitoring procedures, kept current with real-world performance.

## 5. Usability (Us1–Us5)

Usability follows ISO 9241-11: effectiveness, efficiency and satisfaction for specified users, goals and context. Assess task efficiency, satisfaction and error frequency together.

- **Requirements (Us1):** focus groups, interviews and observation of radiology workflows; document usability goals and revisit them; follow FDA human-factors and usability engineering guidance; design for learnability and memorability; integrate with EHR and PACS.
- **Human-AI interaction and oversight (Us2):** dashboards for reviewing AI decisions, the ability to query the model's reasoning, analysis of interaction logs, in-app feedback, and uncertainty displayed alongside explanations.
- **Training (Us3):** guides, tutorials and workshops by expertise level; courses on practical use and common pitfalls; case-based and scenario-based training, including rare critical cases; keep training updated.
- **User experience (Us4):** test with diverse user groups (time-on-task, error rates), measure satisfaction (perceived ease and reliability), use questionnaires and semi-structured interviews per institution, and benchmark efficiency before and after implementation.
- **Clinical utility and safety (Us5):** feedback loops for iterative improvement and retraining; uncertainty warnings and clear communication of limits; simulate adverse scenarios; multi-centre real-world validation.

## 6. Robustness (R1–R3)

- **Sources of variation (R1):** imaging (vendor, model and reconstruction; acquisition parameters such as sequence timing and voxel size; physiology, motion and artefacts; patient factors; derived or manipulated images, including adversarial lesion injection) and annotation (labelling across MR weightings or dynamic phases, inter-observer segmentation variability, where majority voting can reduce uncertainty, and the need for standard annotation protocols).
- **Representative training data (R2):** multi-centre data or privacy-preserving federated learning; European data infrastructures such as EUCAIM; multi-centre, multi-vendor challenges for benchmarking; longitudinal performance monitoring on diverse data.
- **Evaluation (R3):** repeatability with test-retest data, external validation, stress tests under extreme conditions, subgroup performance.
- **Optimisation (R3, G3):** phantoms for inter-scanner calibration, feature harmonisation pipelines, image harmonisation (eg, histogram normalisation), synthetic augmentation with GANs or VAEs, regularisation, transfer learning, domain adaptation.

## 7. Explainability (E1–E2)

- **Defining needs (E1):** involve clinicians early, present methods intuitively, and consider evaluating explanation user experience with a usability framework such as MUsE (derived from ISO 9241-11). Decide between local explanations (eg, Grad-CAM heatmaps) and model-level explanations (eg, concept activation vectors, TCAV); post-hoc attribution (Grad-CAM, Integrated Gradients, Guided Backprop) versus inherently interpretable models (eg, ProtoPNet prototypes, anatomical priors); and whether to annotate clinical concepts for concept-based models (eg, capsule networks encoding nodule attributes).
- **Evaluating explanations (E2):** qualitative evaluation with clinicians (understandability, justification of the decision, visual quality, helpfulness). In one radiology-resident study, only counterfactual explanations significantly improved understanding over no explanation. The System Causability Scale measures explanation utility. Run collaborative human-AI studies with and without explanations to catch explanation-induced bias; for example, attribution maps in a diabetic retinopathy study led ophthalmologists to over-estimate normal cases.
- **Cautions to pass on:** post-hoc explanations can mislead and do not show *how* highlighted regions drive a decision; inherently interpretable models may trade some accuracy; some authors argue for rigorous internal and external validation rather than mandated explainability. Models have been shown to rely on confounders such as laterality markers, which explanations can help expose.

## 8. General (G1–G7)

- **Stakeholders (G1):** co-creation sessions; select stakeholders by their problem and solution knowledge; iterative feedback loops with clinical users, policymakers, data scientists and IT staff; patient and public involvement through advisory groups and consultations. Radiographers and medical physicists also shape data quality and AI performance and should be involved.
- **Privacy and security (G2):** anonymisation, federated learning and decentralised storage rather than centralisation; secure multi-party computation, differential privacy and homomorphic encryption; role-based access control and integrity mechanisms.
- **Addressing risks (G3):** a tailored mitigation plan for robustness, generalisability and bias, with continual risk assessment, including adversarial attacks and stress tests across modalities, demographic shifts and edge cases.
- **Evaluation plan (G4):** dataset selection, validation protocol, metrics, reference methods and **sample size estimation**; longitudinal studies; benchmarking against established diagnostic standards.
- **Regulation (G5):** see section 9.
- **Ethics (G6):** embedded ethics; clinicians' concerns about annotation workload, human oversight and the sustainability of human-in-the-loop systems; AI should support, not replace, clinical judgment.
- **Social and environmental issues (G7):** cost and quality impact, equitable access across high- and low-resource settings, energy use, maintainability and long-term support, and avoiding radiologist deskilling through training and human-AI collaboration strategies.

## 9. Regulation and prioritisation in imaging

- **EU AI Act crosswalk** (summarised from the paper's Table VIII; check the paper and current law before relying on it):
  - Fairness: Art. 10 (data governance), Art. 9 (risk management)
  - Traceability: Art. 12 (record-keeping), Art. 13 (transparency)
  - Usability: Art. 14 (human oversight), Annex III (high-risk uses)
  - Robustness: Art. 15 (accuracy, robustness, cybersecurity)
  - Explainability: Art. 13, Recital 47
  - Risk management: Art. 9, plus post-market monitoring (the paper cites Arts. 61–63, which is draft numbering; in the adopted Regulation (EU) 2024/1689, post-market monitoring is Art. 72 and serious-incident reporting is Art. 73. The Act was amended in 2026 by Regulation (EU) 2026/1744, so check the consolidated text)
- **Regulations and standards the paper lists for radiology AI:** EU MDR (most imaging AI software is class IIa or IIb), AI Act, Data Act, GDPR, CE marking, ISO 13485 (quality management), ISO 27001 (information security), IEC 62304 (software lifecycle), IEC 82304-1 (health software product safety). Add FDA pathways for the US.
- **Prioritising in resource-constrained settings:** when not everything can be done at once, the paper suggests prioritising what regulation mandates (risk management, documentation), what most affects clinical safety (bias detection and mitigation, robustness validation) and what builds early trust (human oversight, explainability). Its example schema ranks traceability, fairness and usability actions first; robustness and explainability actions next; and harmonisation across centres, continuous learning and federated infrastructure as aspirational. This is an example for phasing work. It does **not** replace the BMJ research/deployable compliance levels: report BMJ levels first and use this only to order a roadmap.
- **Trade-offs between principles:** explainability may limit model complexity; traceability can add workflow burden that hurts usability; fairness may need sensitive attributes that complicate privacy. Resolve them through interdisciplinary co-design and implementation proportional to the intended use.
- **Expert count:** the paper describes the FUTURE-AI consensus as involving more than 130 experts, whereas the BMJ paper reports 117 in the final consortium. Quote the BMJ figure when describing the guideline.
