# The 30 FUTURE-AI recommendations: what each asks and what evidence counts

Source: Lekadir K, et al. FUTURE-AI: international consensus guideline for trustworthy and deployable artificial intelligence in healthcare. *BMJ* 2025;388:e081554. Table 2 titles and compliance levels are reproduced; descriptions are condensed and adapted under the Creative Commons Attribution-NonCommercial 4.0 licence. The BMJ article is the authoritative version. Where the arXiv preprint (2309.12325v3) differs, follow the BMJ version.

## Contents

1. How to read this file
2. Compliance table (Table 2)
3. Fairness (F1–F3)
4. Universality (Un1–Un4)
5. Traceability (T1–T6)
6. Usability (Us1–Us5)
7. Robustness (R1–R3)
8. Explainability (E1–E2)
9. General (G1–G7)
10. Facts that are easy to get wrong

## 1. How to read this file

Each recommendation has:

- **ID**: the letters used in the BMJ paper's figure 3 (F, Un, T, Us, R, E, G) and the number. Always use these IDs and the official titles in outputs.
- **Res / Dep**: the consortium's expected compliance for research or proof-of-concept tools and for deployable tools. `++` means highly recommended and `+` means recommended.
- **Phase**: the lifecycle phase where the BMJ operationalisation tables (Tables 3–6) place it. Practical steps for each are listed in `practical-steps.md`.
- **What it asks**: a condensed reading of the BMJ text.
- **Evidence that counts**: what to look for in a paper, report, model card, repository or project.
- **Do not over-credit**: common ways a source seems to address the item but does not.

The guideline deliberately avoids prescribing specific techniques. The examples given are illustrations, not requirements. Judge whether the *intent* of the recommendation is met with a method suitable for the use case.

## 2. Compliance table (BMJ Table 2)

| ID | Recommendation (official title) | Res | Dep | Phase |
|---|---|---|---|---|
| F1 | Define any potential sources of bias from an early stage | ++ | ++ | Design |
| F2 | Collect information on individuals' and data attributes | + | + | Development |
| F3 | Evaluate potential biases and, when needed, bias correction measures | + | ++ | Evaluation |
| Un1 | Define intended clinical settings and cross setting variations | ++ | ++ | Design |
| Un2 | Use community defined standards (eg, clinical definitions, technical standards) | + | + | Design |
| Un3 | Evaluate using external datasets and/or multiple sites | ++ | ++ | Evaluation |
| Un4 | Evaluate and demonstrate local clinical validity | + | ++ | Deployment |
| T1 | Implement a risk management process throughout the AI lifecycle | + | ++ | Design (continuous) |
| T2 | Provide documentation (eg, technical, clinical) | ++ | ++ | Evaluation |
| T3 | Define mechanisms for quality control of the AI inputs and outputs | + | ++ | Deployment |
| T4 | Implement a system for periodic auditing and updating | + | ++ | Deployment |
| T5 | Implement a logging system for usage recording | + | ++ | Deployment |
| T6 | Establish mechanisms for AI governance | + | ++ | Deployment |
| Us1 | Define intended use and user requirements from an early stage | ++ | ++ | Design |
| Us2 | Establish mechanisms for human-AI interactions and oversight | + | ++ | Development |
| Us3 | Provide training materials and activities (eg, tutorials, hands-on sessions) | + | ++ | Deployment |
| Us4 | Evaluate user experience and acceptance with independent end users | + | ++ | Evaluation |
| Us5 | Evaluate clinical utility and safety (eg, effectiveness, harm, cost-benefit) | + | ++ | Evaluation |
| R1 | Define sources of data variation from an early stage | ++ | ++ | Design |
| R2 | Train with representative real world data | ++ | ++ | Development |
| R3 | Evaluate and optimise robustness against real world variations | ++ | ++ | Evaluation |
| E1 | Define the need and requirements for explainability with end users | ++ | ++ | Design |
| E2 | Evaluate explainability with end users (eg, correctness, impact on users) | + | + | Evaluation |
| G1 | Engage interdisciplinary stakeholders throughout the AI lifecycle | ++ | ++ | Design (continuous) |
| G2 | Implement measures for data privacy and security | ++ | ++ | Development |
| G3 | Implement measures to address identified AI risks | ++ | ++ | Development |
| G4 | Define adequate evaluation plan (eg, datasets, metrics, reference methods) | ++ | ++ | Evaluation |
| G5 | Identify and comply with applicable AI regulatory requirements | + | ++ | Deployment |
| G6 | Investigate and address application specific ethical issues | + | ++ | Design |
| G7 | Investigate and address social and societal issues | + | + | Design |

Counts from this table: **13 recommendations are highly recommended for research tools** (F1, Un1, Un3, T2, Us1, R1, R2, R3, E1, G1, G2, G3, G4) and **26 for deployable tools** (all except F2, Un2, E2, G7).

## 3. Fairness

Principle: an AI tool should perform the same across individuals and groups, including under-represented and disadvantaged groups. Because perfect fairness may be unattainable, biases must at least be identified, reported and minimised so performance is at least highly similar across subgroups.

### F1 — Define any potential sources of bias from an early stage (Res ++, Dep ++)

- **What it asks:** at the design phase, the interdisciplinary team identifies application-specific types and sources of bias: group attributes (sex, gender, age, ethnicity, socioeconomic status, geography), medical profiles (comorbidities, disability), and human or technical biases in acquisition, labelling, curation or feature selection.
- **Evidence that counts:** an explicit list or analysis of plausible bias sources for *this* application, ideally with clinicians or other stakeholders. Application-specific attributes beyond the standard ones (eg, breast density for breast cancer, skin colour for dermatology) are a strong signal.
- **Do not over-credit:** a generic "AI may be biased" sentence in the limitations; reporting the demographics table without reasoning about which attributes could cause bias.

### F2 — Collect information on individuals' and data attributes (Res +, Dep +)

- **What it asks:** collect relevant individual attributes (sex, gender, age, ethnicity, risk factors, comorbidities, disabilities), subject to consent and ethics approval, balancing non-discrimination against re-identification risk. Also collect data provenance: centre, machine, preprocessing, annotation process. When complete collection is not feasible, decide case by case between imputing missing attributes and excluding incomplete samples.
- **Evidence that counts:** the attributes recorded for the dataset, data provenance (site, vendor, protocol, annotator), how missing attributes were handled, and ethics/consent coverage for collecting them.
- **Do not over-credit:** attributes that exist in the source dataset but were never used or reported.

### F3 — Evaluate potential biases and, when needed, bias correction measures (Res +, Dep ++)

- **What it asks:** where attributes are available, apply bias detection with fairness metrics (eg, true positive rate parity, statistical parity, group fairness, equalised odds). Test mitigation (resampling, bias-free representations, equalised odds post-processing) and its effect on both fairness and accuracy. Document and report remaining bias (links to T2).
- **Evidence that counts:** subgroup performance results with a stated fairness metric and criterion; mitigation experiments with their accuracy trade-off; residual bias stated in the paper or documentation.
- **Do not over-credit:** overall performance only; subgroup numbers without any fairness criterion or discussion.

## 4. Universality

Principle: the tool should generalise beyond the environment where it was built: to new patients, new users and, when applicable, new sites, and be as interoperable and transferable as its intended reach requires.

### Un1 — Define intended clinical settings and cross setting variations (Res ++, Dep ++)

- **What it asks:** specify where the tool will be used (primary care, hospital, home, low or high-resource settings, one or several countries) and anticipate obstacles across settings (end users, clinical definitions, equipment, IT infrastructure).
- **Evidence that counts:** a stated target setting and resource assumptions (eg, needs MRI >1.5 T, or is meant for low-field or portable devices); discussion of variations across intended settings.
- **Do not over-credit:** naming the dataset's hospital is not defining the intended setting.

### Un2 — Use community defined standards (Res +, Dep +)

- **What it asks:** build on community standards: clinical definitions from medical societies, ontologies (SNOMED CT), data models (OMOP), interface standards (DICOM, HL7 FHIR), annotation protocols (eg, BI-RADS), evaluation criteria (eg, Metrics Reloaded for imaging), technical standards (IEEE, ISO; eg, IEEE 2801-2022).
- **Evidence that counts:** named standards for the clinical task definition, labelling, data format and evaluation metrics.
- **Do not over-credit:** using a public dataset does not by itself mean standards were followed.

### Un3 — Evaluate using external datasets and/or multiple sites (Res ++, Dep ++)

- **What it asks:** technical validation on external data distinct from training data (reference or benchmark datasets that approximate real-world variation). Except for single-centre tools, clinical evaluation at several sites. If generalisability is limited, apply and test mitigation (transfer learning, domain adaptation).
- **Evidence that counts:** a held-out *external* test set from different centres, scanners or populations; per-site results; explicit confirmation that no evaluation data were used in training.
- **Do not over-credit:** a random split or cross-validation within one dataset is internal validation, even if the dataset is multi-centre. A multi-centre dataset split at random without holding out centres is not external validation. A **temporal hold-out from the same sites** is temporal validation: valuable, but still internal. Say so in those words, and ask for held-out sites (eg, leave-one-hospital-out) or new sites.

### Un4 — Evaluate and demonstrate local clinical validity (Res +, Dep ++)

- **What it asks:** at each deployment site, check fit with local workflows and performance on the local population; if performance drops, recalibrate or fine-tune and test again.
- **Evidence that counts:** a local validation study, site-specific calibration, integration and workflow assessment, comparison with local clinicians.
- **Do not over-credit:** external validation at other sites is Un3, not Un4.

## 5. Traceability

Principle: document and monitor the tool's whole trajectory, from development and validation to deployment and use, for transparency, accountability, auditing and timely updates.

### T1 — Implement a risk management process throughout the AI lifecycle (Res +, Dep ++)

- **What it asks:** analyse risks, their likelihood, effects and risk-benefit balance; define, monitor and update mitigations; keep a risk management file. Covers the FUTURE-AI risks (bias, harm, data breach), application-specific risks and operational risks: misuse, use outside the target population, use by unintended users, hardware failure, wrong annotations or inputs, adversarial attacks. Post-deployment mitigations include warnings, withdrawing the tool from use, reprocessing or reacquiring inputs, or reverting to human judgment.
- **Evidence that counts:** a risk analysis or risk management file (eg, aligned with ISO 14971 for devices), a structured list of risks with likelihood, consequence and mitigation, and a monitoring plan.
- **Do not over-credit:** a limitations paragraph is not a risk management process.

### T2 — Provide documentation (Res ++, Dep ++)

- **What it asks:** create and maintain (a) an AI information leaflet for citizens and professionals (intended use, risks, instructions), (b) technical documentation for developers, health organisations and regulators (model properties, training and test data, evaluation, biases and limitations, audits and updates; eg, model cards, AI passport), (c) a publication following AI reporting guidelines (eg, TRIPOD+AI, CLAIM), and (d) the risk management file.
- **Evidence that counts:** for a paper, adherence to a named reporting guideline with a completed checklist, plus detailed technical reporting; for a released model, a model card or equivalent covering intended use, data, evaluation and limitations.
- **Do not over-credit:** a paper alone covers only part (c). For research tools, a good publication plus technical details usually satisfies the research-stage expectation; deployable tools need all four.

### T3 — Define mechanisms for quality control of the AI inputs and outputs (Res +, Dep ++)

- **What it asks:** continuous monitoring and quality control of inputs and outputs: missing or out-of-range values, inconsistent formats or units, wrong annotations or preprocessing, implausible outputs. Provide calibrated uncertainty estimates.
- **Evidence that counts:** out-of-distribution or image-quality checks, output sanity checks, calibrated uncertainty, quality dashboards, user issue reporting.
- **Do not over-credit:** reporting a confidence score is not calibrated uncertainty unless calibration is assessed.

### T4 — Implement a system for periodic auditing and updating (Res +, Dep ++)

- **What it asks:** a configurable audit system with defined datasets and schedule (eg, yearly) that detects data or concept drift, new biases, performance degradation or changes in user decisions, followed by necessary updates.
- **Evidence that counts:** an audit plan (schedule, criteria, datasets, auditor role), drift detection, an update procedure and monitoring of update effects.

### T5 — Implement a logging system for usage recording (Res +, Dep ++)

- **What it asks:** privacy-preserving logging of user actions, accessed data, AI predictions and clinical decisions, and encountered issues, with time-series analysis of use.
- **Evidence that counts:** a logging specification (what is logged, retention, access control, encryption) and log analysis.

### T6 — Establish mechanisms for AI governance (Res +, Dep ++)

- **What it asks:** after deployment, assign roles for risk management, auditing, maintenance and supervision; define responsibilities for AI-related errors among clinicians, centres, developers and manufacturers; set accountability mechanisms (individual and collective liability, compensation and support for affected patients).
- **Evidence that counts:** a governance structure with named roles, responsibility allocation and an accountability or incident process.

## 6. Usability

Principle: end users should be able to use the tool efficiently and safely in their real environment, and it should be clinically useful and safe.

### Us1 — Define intended use and user requirements from an early stage (Res ++, Dep ++)

- **What it asks:** engage clinical experts, end users (patients, physicians) and other stakeholders early to define intended use, user requirements (eg, interfaces) and human factors (digital literacy, age group, ergonomics, automation bias). Pay attention to workflow fit, system-level implementation and interaction with other (AI) tools. Majority voting among diverse stakeholders can help prioritise broadly relevant clinical problems.
- **Evidence that counts:** a stated clinical need, target users, inputs, outputs and functions, with evidence the requirements came from users.
- **Do not over-credit:** a clinical motivation paragraph written by the developers alone.

### Us2 — Establish mechanisms for human-AI interactions and oversight (Res +, Dep ++)

- **What it asks:** interfaces that let users operate the model, annotate inputs in a standardised way, and verify inputs and results; human-in-the-loop checks (flagging biases, errors or implausible explanations) and the ability to overrule the AI. Oversight should be use-case specific and revisited over time (links to T4).
- **Evidence that counts:** described user or programming interface, override and correction mechanisms, quality-control steps for users, feedback channels.

### Us3 — Provide training materials and activities (Res +, Dep ++)

- **What it asks:** tutorials, manuals, examples and hands-on sessions in accessible formats and languages, tailored to different end users, including AI and health literacy.
- **Evidence that counts:** user documentation and training plans; for open-source research tools, tutorials and worked examples count toward the research-stage expectation.

### Us4 — Evaluate user experience and acceptance with independent end users (Res +, Dep ++)

- **What it asks:** usability evaluation in real-world settings with representative and diverse users (sex, gender, age, role, digital proficiency, disability): satisfaction (eg, System Usability Scale), performance and productivity, human factors (confidence, learnability, automation bias), and time to competency.
- **Evidence that counts:** a usability study with independent users and named instruments.
- **Do not over-credit:** a reader study measuring diagnostic accuracy is not a usability evaluation unless it also measures user experience.

### Us5 — Evaluate clinical utility and safety (Res +, Dep ++)

- **What it asks:** show benefit for patients (earlier diagnosis, better outcomes), clinicians (productivity, quality of care) and/or organisations (cost, workflow) against current standard of care, and show the tool does not cause harm to individuals or groups, eg, through a randomised trial or in silico trial.
- **Evidence that counts:** a clinical study design (RCT, prospective study, reader study with versus without AI, in silico trial), patient-relevant outcomes, safety and adverse events, cost-effectiveness.
- **Do not over-credit:** AUC or Dice alone is technical performance, not clinical utility.

## 7. Robustness

Principle: the tool should maintain performance under expected and unexpected variations in input data.

### R1 — Define sources of data variation from an early stage (Res ++, Dep ++)

- **What it asks:** at the design phase, inventory the variations that may affect the tool: equipment and manufacturers, machine faults, protocol and acquisition differences, operator differences, annotation variability, artefacts and noise, context (eg, emergency settings), adversarial attacks.
- **Evidence that counts:** an explicit list of expected variations, ideally drawn up with clinicians, technicians or vendors.

### R2 — Train with representative real world data (Res ++, Dep ++)

- **What it asks:** select, analyse and enrich training data so it represents the variations identified in R1 (demographic, clinical, acquisition, operational). Artificial enhancement (augmentation, synthesis, harmonisation) can help. Representative data also supports fairness estimation.
- **Evidence that counts:** training data description showing coverage of relevant demographics, disease subgroups, vendors, protocols and sites, and justification of representativeness.
- **Do not over-credit:** a large dataset is not necessarily representative; a single-vendor single-site dataset rarely is.

### R3 — Evaluate and optimise robustness against real world variations (Res ++, Dep ++)

- **What it asks:** robustness studies under real-world conditions (test-retest, multi-vendor data, different technicians or annotators) and simulated variations (noise, blur, artefacts, repeatability tests); implement and test mitigations (regularisation, augmentation, harmonisation, normalisation, domain adaptation).
- **Evidence that counts:** stress tests, performance across vendors or protocols, test-retest analysis, perturbation experiments with results.

## 8. Explainability

Principle: the tool should provide clinically meaningful information about the logic behind its decisions, so users can interpret outputs, understand capabilities and limits, and intervene.

### E1 — Define the need and requirements for explainability with end users (Res ++, Dep ++)

- **What it asks:** decide with end users and domain experts *whether* explainability is needed (eg, often not for segmentation, critical for diagnosis) and, if so, its goal (overall model behaviour versus local per-decision explanations), the suitable approach and limits to monitor (eg, over-reliance).
- **Evidence that counts:** a reasoned decision about explainability needs, made with users. A documented decision that explanations are *not* needed, with reasons, satisfies E1.
- **Do not over-credit:** adding Grad-CAM heatmaps without asking whether or why users need them.

### E2 — Evaluate explainability with end users (Res +, Dep +)

- **What it asks:** evaluate explanations quantitatively (correctness: fidelity, consistency, completeness, sensitivity to noise) and qualitatively with users (satisfaction, confidence, clinical performance); identify limitations such as clinically incoherent explanations, sensitivity to noise or attacks, or unwarranted confidence and over-reliance.
- **Evidence that counts:** an explanation evaluation with metrics and/or a user study.
- **Do not over-credit:** showing a few attractive saliency maps.
- **Not applicable** when E1 established that explanations are not needed.
- **Example user-study questions** (illustrative): Were the explanations clear? Were they consistent across cases? Did they change your confidence in the decision, and appropriately? Were the visualisations easy to use? Did they help you catch errors?

## 9. General

### G1 — Engage interdisciplinary stakeholders throughout the AI lifecycle (Res ++, Dep ++)

- **What it asks:** continuous engagement of healthcare professionals, citizens, patient representatives, ethicists, data managers and legal experts through working groups, advisory boards, interviews, co-creation workshops and surveys.
- **Evidence that counts:** described engagement activities, co-authorship or advisory roles of clinicians and patients, patient and public involvement statements.

### G2 — Implement measures for data privacy and security (Res ++, Dep ++)

- **What it asks:** privacy and security across the lifecycle: privacy-enhancing techniques (differential privacy, encryption, federated learning), data protection impact assessment, data governance after deployment (eg, access logging); if de-identifying (pseudonymisation, k-anonymity), weigh re-identification risk; protect the tool against malicious or adversarial attacks (system-level cybersecurity, attack detection or mitigation). Comply with data protection law (GDPR, HIPAA).
- **Evidence that counts:** de-identification method, ethics approval and data agreements, DPIA, access control, security measures, privacy techniques with evaluation.

### G3 — Implement measures to address identified AI risks (Res ++, Dep ++)

- **What it asks:** a modelling plan aligned with application requirements; after a baseline model, implement mitigations for risks identified at design (F1 to E1): robustness (regularisation, augmentation, harmonisation, domain adaptation), generalisability (transfer learning, knowledge distillation) and fairness (resampling, bias-free representations, equalised odds post-processing).
- **Evidence that counts:** a baseline, documented limitations of the baseline, and mitigation methods chosen *because of* identified risks, with their effect measured.

### G4 — Define adequate evaluation plan (Res ++, Dep ++)

- **What it asks:** a planned evaluation covering every relevant dimension of trustworthiness (robustness, clinical safety, fairness, drift, usability, explainability), test data well separated from training (no leakage), metrics chosen for their strengths and flaws (eg, Metrics Reloaded), and benchmarking against reference tools or standard practice.
- **Evidence that counts:** pre-specified evaluation plan, leakage-safe splits (patient-level), justified metrics, comparison with standard of care or reference methods, ideally with confidence intervals and statistical testing.

### G5 — Identify and comply with applicable AI regulatory requirements (Res +, Dep ++)

- **What it asks:** identify early the regulations that apply in the intended markets (eg, EU AI Act, which treats healthcare AI as high risk, and MDR; FDA software as a medical device pathways such as 510(k) or De Novo) and plan milestones toward compliance (technical verification, pivotal clinical study, risk and quality management, post-market follow-up).
- **Evidence that counts:** a stated regulatory classification and pathway, quality management system, regulatory clearance or certification for deployed tools.
- **Note:** an assessment against FUTURE-AI is not a regulatory conformity assessment.

### G6 — Investigate and address application specific ethical issues (Res +, Dep ++)

- **What it asks:** beyond generic ethics (privacy, transparency, equity, autonomy), developers, domain experts and professional ethicists identify and address ethical issues specific to the application (eg, emotional impact of a paediatric tool), and follow local ethical AI frameworks.
- **Evidence that counts:** ethicist involvement, an application-specific ethics analysis. Ethics committee approval for data use is necessary but not sufficient.

### G7 — Investigate and address social and societal issues (Res +, Dep +)

- **What it asks:** assess and mitigate social and environmental impacts: working conditions and power relations, deskilling, dehumanisation of care, health literacy, public perception, and environmental footprint. The BMJ version adds environmental practices: energy-efficient algorithms (pruning, quantisation, edge computing), collecting only the data needed (federated learning to limit data movement), and monitoring and reporting energy use, emissions and waste. The BMJ text titles the section "Investigate social and environmental issues"; Table 2 keeps "social and societal issues".
- **Evidence that counts:** a social impact discussion with mitigations, workforce training plans, reported compute or carbon footprint.

## 10. Facts that are easy to get wrong

- 30 recommendations, 6 principles plus a General category. Counts per principle: F 3, Un 4, T 6, Us 5, R 3, E 2, G 7.
- Highly recommended: 13 for research tools, 26 for deployable tools (BMJ Table 2). The arXiv v3 text says "only 12" for research tools, but its own Table 2 shows 13; use Table 2.
- The consortium had 117 experts from 50 countries; the process took 24 months and a modified Delphi approach; every recommendation was approved with less than 5% disagreement.
- FUTURE-AI is a best-practice guideline for developing and deploying trustworthy AI. It is *not* a reporting guideline (those are TRIPOD+AI, CLAIM, CONSORT-AI and others, which T2 asks you to follow), it defines no numeric score, and it confers no certification.
- The first recommendation of each principle (F1, Un1, T1, Us1, R1, E1) asks the team to define what the principle means for *their* use case. Judge later items against what was defined there.
- FUTURE-AI is meant as a living framework; the FUTURE-AI Consortium publishes updates and a self-assessment checklist.

## 11. Key terms (from the FUTURE-AI glossary, condensed)

- **AI tool**: the AI model plus the user interface that end users operate for a clinical task. **AI model**: the trained program alone.
- **AI validation** assesses a model's performance; **AI evaluation** assesses the tool's added value in its intended clinical setting.
- **Data drift**: change in the distribution of the model's input data over time. **Concept drift**: change in the relationship between inputs and outputs.
- **Human oversight**: procedures ensuring a human (eg, a clinician) supervises use, can overrule the AI and takes the final decision.
- **Third-party evaluator**: an independent evaluator who took no part in designing or developing the tool.
- **Trustworthy vs responsible AI**: trustworthy describes the tool's proven characteristics as perceived by stakeholders; responsible describes the developers', evaluators' and managers' conduct and methods for achieving them.
- **Proof-of-concept AI**: ML-TRL 1–4. **Deployable AI**: TRL 5–9 (see `maturity-levels.md`).

## 12. Limitations the guideline itself acknowledges

Mention these when users over-interpret an assessment:

- Applicability varies by use case, and standards for several recommendations do not yet exist or are changing; the guideline deliberately avoids prescribing techniques.
- Integration into regulatory procedures is future work; liability (who audits, who is accountable for errors) is unresolved; current regulation limits post-release model updates, which conflicts with continuous local fine-tuning.
- Implementation can be costly, which may widen gaps for small developers and resource-limited health systems; adopting the recommendations early is argued to be cheaper than retrofitting.
- FUTURE-AI is a living framework; check the consortium's latest guidance for updates.

