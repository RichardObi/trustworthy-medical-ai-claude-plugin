# FUTURE-AI practical steps by lifecycle phase

Adapted from the BMJ paper's Tables 3–6 ("Practical steps and examples to implement FUTURE-AI recommendations"), Lekadir et al., *BMJ* 2025;388:e081554, Creative Commons Attribution-NonCommercial 4.0 licence. Each recommendation is broken into operations, with example approaches after the arrow. Examples are illustrations; the guideline leaves method choice to the development team.

Use this file to: plan a project phase by phase, turn gaps into concrete next actions, write work packages for a proposal, or ask targeted self-assessment questions (turn each operation into "Have you …?").

The guideline frames the lifecycle as agile and iterative (BMJ figure 3), not strictly linear: design → development → evaluation → deployment, with risk management (T1) and stakeholder engagement (G1) running throughout.

## Contents

1. Design phase
2. Development phase
3. Evaluation phase
4. Deployment phase

## 1. Design phase

Starts human-centred and risk-aware: engage stakeholders and analyse clinical, technical, ethical and social requirements, ending with a list of specifications and a list of risks to monitor.

**G1 Engage interdisciplinary stakeholders**
- Identify all relevant stakeholders → patients, GPs, nurses, ethicists, data managers
- Provide information on the AI tool and on AI → educational seminars, training materials, recorded talks
- Establish communication channels → regular meetings, one-to-one interviews, a shared collaboration space
- Organise co-creation consensus meetings → eg, one-day workshop with about 15 multidisciplinary stakeholders
- Gather feedback qualitatively → surveys, focus groups, narrative interviews

**Us1 Define intended use and user requirements**
- Define the clinical need and the tool's goal → risk prediction, disease detection, image quantification
- Define the end users → patients, cardiologists, radiologists, nurses
- Define the model's inputs → symptoms, vital signs, ECG, image scan, genetic test
- Define functionalities and interfaces → data input, prediction, explanation, uncertainty estimation
- Define requirements for human oversight → visual quality control, manual corrections
- Adjust requirements for each end-user subgroup → by role, age group, digital literacy

**Un1 Define intended clinical settings and cross-setting variations**
- Define the healthcare setting(s) → primary care, hospital, remote care facility, home care
- Define resources needed at each setting → personnel, equipment (eg, MRI >1.5 T), IT infrastructure
- State whether the tool targets high-end and/or low-resource settings → high-field vs low-field MRI, high-end vs portable ultrasound
- Identify cross-setting variations → data formats, equipment, protocols, IT infrastructure

**R1 Define sources of data heterogeneity**
- Engage stakeholders to assess heterogeneity → clinicians, technicians, data and IT managers, radiologists, device vendors
- Equipment-related variation → devices, manufacturers, calibrations, low-cost to high-end machines
- Protocol-related variation → sequences, acquisition protocols, annotation methods, sampling rates, preprocessing
- Operator-related variation → experience, fatigue, subjective judgment, technique
- Artefacts and noise → image noise, motion artefacts, signal dropout, sensor malfunction
- Context-specific variation → lower-quality acquisitions in emergency units or at peak times

**F1 Define any potential sources of bias**
- Engage stakeholders to define bias sources → patients, clinicians, epidemiologists, ethicists, social carers
- Standard attributes that may affect fairness → sex, age, socioeconomic status
- Application-specific sources beyond standard attributes → skin colour in skin cancer detection, breast density in breast cancer detection
- Human biases → data labelling, data curation

**E1 Define the need and requirements for explainability**
- Engage end users → clinicians, technicians, patients
- Decide whether explainability is necessary → often not for segmentation, critical for diagnosis
- If needed, set its objectives → understanding the model, aiding diagnostic reasoning, justifying treatment recommendations
- Choose suitable approaches → visual explanations, feature importance, counterfactuals
- Tailor explanations to user groups → heatmaps for clinicians, feature importance for patients

**G6 Investigate ethical issues**
- Consult ethicists → specialised in medical AI and/or the domain (eg, paediatrics)
- Check alignment with ethical values → autonomy, information, consent, confidentiality, equity
- Identify application-specific issues → eg, emotional impact of a paediatric tool on children
- Comply with local ethical AI frameworks → European, UK, US, Canadian, Chinese, Indian, Japanese, Australian guidance and others

**G7 Investigate social and environmental issues**
- Assess social and environmental impact → workforce displacement, worse working conditions, deskilling, dehumanised care, reduced health literacy, carbon footprint, negative public perception
- Define mitigations → physician-patient communication interfaces, workforce training, education, energy-efficient computing, public engagement
- Optimise algorithms for energy efficiency → pruning, quantisation, edge computing
- Use data responsibly → collect only what is needed; federated learning to limit data movement
- Monitor and report environmental impact → energy use, carbon emissions, waste

**Un2 Use community-defined standards**
- Standard definition of the clinical task → eg, a medical society's definition of heart failure
- Standard labelling method → eg, BI-RADS in breast imaging
- Standard ontology or format for inputs → DICOM for imaging, SNOMED for clinical data
- Technical standards → eg, IEEE 2801-2022 for medical AI software
- Standard evaluation criteria → Metrics Reloaded for imaging; established fairness metrics

**T1 Implement a risk management process**
- Identify clinical, technical, ethical and societal risks → bias against under-represented groups, poor generalisability to low-resource sites, data drift, non-acceptance, sensitivity to noise
- Identify operational risks → misuse from insufficient training, use outside the target population (eg, patients with implants), use by unintended users, hardware failure, wrong annotations, adversarial attacks
- Rate likelihood → very likely, likely, possible, rare
- Rate consequences → patient harm, discrimination, opacity, loss of autonomy, re-identification
- Prioritise by likelihood and consequence → eg, bias risk if attributes are excluded vs re-identification risk if they are collected
- Plan development-time mitigations → data enhancement, augmentation, bias correction, domain adaptation, transfer learning, continuous learning
- Plan post-deployment mitigations → user warnings, withdrawing the tool from use, reprocessing or reacquisition, alternative procedure or human judgment only
- Monitor risks over time → eg, risk reassessment every six months
- Keep a risk management file → all risks, likelihood, consequences, mitigations, monitoring strategy

## 2. Development phase

Collect representative data for training and testing, and implement a development plan with mitigation strategies and human-centred mechanisms that meet the design requirements.

**R2 Collect a representative training dataset**
- Demographic variation → age, sex, ethnicity, socioeconomic status
- Clinical variation → disease subgroups, treatment protocols, outcomes, rare cases
- Real-world practice variation → acquisition protocols, annotations, equipment, operational factors (eg, patient motion)
- Artificial enhancement to mimic real conditions → augmentation, synthesis (eg, low-quality data, noise), harmonisation, homogenisation

**F2 Collect information on individuals' and data attributes**
- Request approval to collect personal attributes → sex, age, ethnicity, socioeconomic status
- Collect standard attributes where available and allowed → sex, age, nationality, education
- Add application-specific attributes → skin colour, breast density, implants, comorbidity
- Estimate subgroup distributions → eg, male vs female, across ethnic groups
- Record data provenance → centres, equipment, preprocessing, annotation process

**G2 Implement measures for data privacy and security**
- Privacy and security measures → de-identification, federated learning, differential privacy, encryption
- Protection against malicious attacks → firewalls, intrusion detection, regular security audits
- Data protection regulations → GDPR, HIPAA
- Data governance → access control, logging

**G3 Implement measures against identified AI risks**
- Build a baseline model and identify its limitations → bias, poor generalisability
- Improve robustness if needed → regularisation, augmentation, harmonisation, domain adaptation
- Improve generalisability if needed → regularisation, transfer learning, knowledge distillation
- Improve fairness if needed → resampling, bias-free representations, equalised odds post-processing

**Us2 Establish mechanisms for human-AI interaction**
- Standardise preprocessing and labelling → preprocessing pipeline, labelling plug-in
- Interface for using the model → programming interface
- Interfaces for explanations → visual explanations, heatmaps, feature-importance bars
- User-centred quality control of results → visual QC, uncertainty estimation
- User feedback mechanism → feedback interface

## 3. Evaluation phase

Examine every dimension of trustworthiness, not only performance, and produce the documentation.

**G4 Define an adequate evaluation plan**
- Choose the dimensions to evaluate → robustness, clinical safety, fairness, drift, usability, explainability
- Choose test datasets → external dataset from a new hospital, public benchmark
- Compare with standard of care → conventional risk scores, radiologist assessment, clinician decision
- Choose metrics → eg, F1 for classification, concordance index for survival, statistical parity for fairness

**Un3 Evaluate using external datasets and/or multiple sites**
- Identify public datasets → eg, The Cancer Imaging Archive, UK Biobank, the multi-vendor cardiac MRI challenge (MnMs), MAMA-MIA, BraTS
- Identify external private datasets → new prospective data from the same or a different centre
- Select multiple evaluation sites → eg, three sites in one country, five sites in two countries
- Check that data and sites reflect real-world variation → demographics, clinicians, equipment
- Confirm no evaluation data were used in training → yes/no

**F3 Evaluate fairness and bias correction**
- Choose attributes for fairness evaluation → sex, age, skin colour, comorbidity
- Define metrics and criteria → eg, statistical parity difference within [−0.1, 0.1]
- Evaluate and identify biases → eg, fair across age, biased by sex
- Evaluate mitigation → training data resampling, equalised odds post-processing
- Measure mitigation's effect on performance → eg, resampling removed sex bias but lowered accuracy
- Report remaining bias → in the information leaflet and technical documentation (T2)

**Us4 Evaluate user experience**
- Diverse end users → by sex, age, digital proficiency, role, clinical profile
- Satisfaction questionnaires → System Usability Scale
- Performance and productivity → diagnosis time with and without AI, quantification time
- Training of new users → time to competency, difficulties

**Us5 Evaluate clinical utility and safety**
- Clinical evaluation plan → randomised controlled trial, in silico trial
- Patient outcomes → better prevention, earlier diagnosis, more personalised treatment
- Productivity or quality of care → better triage, shorter waits, faster diagnosis, higher intake
- Cost savings → lower diagnostic cost, less overtreatment
- Safety → side effects or major adverse events in trials

**R3 Evaluate robustness**
- Under real-world variation → test-retest data, multi-vendor data
- Under simulated variation → simulated repeatability tests, synthetic noise and artefacts (eg, blur)
- Under end-user variation → different technicians or annotators
- Evaluate robustness mitigations → regularisation, augmentation, noise addition, normalisation, resampling, domain adaptation

**E2 Evaluate explainability**
- Clinical meaningfulness → expert panel review, alignment with guidelines, explanations not pointing to shortcuts
- Quantitative evaluation → fidelity, consistency, completeness, sensitivity to noise
- Qualitative evaluation with users → user tests or questionnaires on confidence and decision-making
- Over-confidence or over-reliance → changes in clinician confidence; performance with and without AI
- Sensitivity to input variation → perturbation stress tests of explanation stability

**T2 Provide documentation**
- Publish using AI reporting guidelines → peer-reviewed paper following TRIPOD+AI (or CLAIM and others)
- Technical documentation → AI passport, model cards (hyperparameters, data, evaluations, limitations)
- Clinical documentation → guidelines for clinical use, AI information leaflet (intended use, conditions, target populations, instructions, benefits, contraindications)
- Risk management file → risks, mitigations, monitoring
- User and training documentation → manuals, training materials, troubleshooting, FAQs
- Locally required documentation → compliance documents and certifications (G5)

## 4. Deployment phase

Ensure local validity, train users, implement monitoring, and secure regulatory compliance.

**Un4 Evaluate and demonstrate local clinical validity**
- Test with local data → local clinical registry
- Identify factors affecting local validity → operators, equipment, workflows, protocols
- Assess workflow integration → interface fits hospital IT or disrupts routine
- Assess local practical utility → time to operate, clinician satisfaction, disruption
- Adjust for local validity → calibration, fine-tuning, transfer learning
- Compare with local clinicians → side-by-side comparison, in silico trial

**T3 Quality control of AI inputs and outputs**
- Detect erroneous inputs → missing-value or out-of-distribution detectors, automated image quality assessment
- Detect implausible outputs → post-processing sanity checks, anomaly detection
- Calibrated uncertainty → per patient or per data point
- Continuous quality monitoring → real-time dashboard of data quality and performance
- User issue reporting → feedback form in the tool

**T4 Periodic auditing and updating**
- Audit schedule → biannual or annual
- Audit criteria and metrics → accuracy, consistency, fairness, data security
- Audit datasets → newly acquired prospective local data
- Drift detection → shifts in input distributions
- Auditor role → internal team or third party
- Updates from audits → model update, re-evaluation, protocol changes, continuous learning
- Reporting of audits and updates → automatic reports to managers and clinicians
- Monitor the effect of updates → on performance and user satisfaction

**T5 Logging for usage recording**
- Log all interactions → user actions, inputs, outputs, clinical decisions
- Define logged data → timestamp, user ID, anonymised patient ID, action, result
- Automatic capture → software recording every data access and operation
- Secure logs → encryption, privacy-preserving techniques
- Access for auditing and troubleshooting → authorised personnel (eg, healthcare or IT managers)
- User issue logging → interface for reporting anomalies
- Log analysis → time-series statistics and alerts for unusual activity

**Us3 Provide training**
- User manuals → instructions, capabilities, limitations, troubleshooting, examples, case studies
- Training materials and activities → self-paced courses, workshops, hands-on sessions
- Accessible formats and languages → text, video, audio; several languages
- Role-specific training → modules for specialists, nurses, patients
- AI and health literacy → application-specific AI concepts (eg, radiomics, explainability), AI-assisted decision-making

**G5 Identify and comply with regulatory requirements**
- Engage regulatory experts → consultants for the intended markets
- Identify regulations by market → FDA software as a medical device (US); MDR and AI Act (EU)
- Identify purpose-specific requirements → eg, De Novo classification
- Plan compliance milestones → technical verification, pivotal clinical trial, risk and quality management, post-market follow-up

**T6 Establish AI governance**
- Assign governance roles → periodic auditing, maintenance, supervision (eg, a healthcare manager)
- Define responsibility for AI-related errors → clinicians, centres, developers, manufacturers
- Define accountability → individual vs collective liability, compensation, patient support
