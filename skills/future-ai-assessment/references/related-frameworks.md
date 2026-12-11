# How FUTURE-AI relates to other guidelines and to SynTRUST

FUTURE-AI says what to *do* to make healthcare AI trustworthy across its lifecycle. Reporting guidelines say what to *report* in a paper. Regulations say what is legally *required*. They complement each other. This file helps pick companions and avoid double-counting. The mappings are this skill's reading, not official crosswalks.

## Reporting guidelines (T2 asks for a publication that follows one)

FUTURE-AI cites these as reporting standards. Recommend the one that matches the study design; do not reproduce their checklists, but point to them.

| Guideline | Use for |
|---|---|
| TRIPOD+AI | Development or validation of prediction models (diagnostic or prognostic) using AI |
| CLAIM (2024 update) | AI in medical imaging studies |
| CONSORT-AI / SPIRIT-AI | Randomised trials of AI interventions / their protocols |
| DECIDE-AI | Early-stage live clinical evaluation of AI decision support |
| PROBAST+AI (PROBAST-AI) | Risk of bias assessment of prediction model studies |
| CLEAR | Radiomics studies |
| STARD-AI | Diagnostic accuracy studies of AI |

Where a reporting checklist and FUTURE-AI overlap (eg, data description, external validation), evidence that satisfies the reporting item usually supports the FUTURE-AI item too. But reporting a fact is not the same as the practice FUTURE-AI asks for. For example, TRIPOD+AI asks you to report how fairness was assessed, while F3 asks that it was assessed.

## Regulation (G5)

- **EU**: AI Act (healthcare AI generally high risk), Medical Device Regulation (MDR) or IVDR, GDPR.
- **US**: FDA software as a medical device pathways (510(k), De Novo, PMA); HIPAA for data.
- **Principle-level crosswalk to the EU AI Act** (following Kondylakis et al., *IEEE JBHI* 2026, Table VIII; the articles are generic to high-risk AI, so the crosswalk also orients non-imaging tools): fairness → Art. 10 (data and data governance) and Art. 9 (risk management); traceability → Art. 12 (record-keeping) and Art. 13 (transparency); usability and oversight → Art. 14 (human oversight); robustness → Art. 15 (accuracy, robustness, cybersecurity); explainability → Art. 13; lifecycle risk management → Art. 9 and Art. 72 (post-market monitoring; Art. 73 serious incidents). Quality management (Art. 17) and technical documentation (Art. 11) relate to T1, T2 and G5. Check the consolidated text: the Act was amended in 2026 (Regulation (EU) 2026/1744).
- For imaging tools, `imaging-methods.md` §9 lists the regulations and standards Kondylakis et al. name for radiology AI (MDR class IIa/IIb, AI Act, Data Act, GDPR, CE marking, ISO 13485, ISO 27001, IEC 62304, IEC 82304-1).
- FUTURE-AI does not replace conformity assessment. When users ask whether a tool is "compliant", say what the evidence shows against each recommendation and suggest they confirm regulatory questions with regulatory experts. You are not a lawyer or regulatory consultant.

## Other trustworthiness frameworks

- **ALTAI** (EU High-Level Expert Group): general AI self-assessment; FUTURE-AI is its healthcare-specific counterpart.
- **WHO guidance on ethics and governance of AI for health**: policy level; FUTURE-AI adds the technical and clinical practice.
- **MLTRL** (Lavin et al. 2022): technology readiness levels used to decide between FUTURE-AI's research and deployable columns (see `maturity-levels.md`).

## SynTRUST (companion skill `syntrust-assessment`)

SynTRUST (Osuala et al., *Medical Image Analysis* 2023) assesses the validation rigour of studies proposing generative models, synthetic data or adversarial training. It was refined to extend the FUTURE-AI imaging recommendations. Use both when a synthesis or adversarial method is part of a clinical AI pipeline. SynTRUST judges whether the synthesis study's claims are trustworthy; FUTURE-AI judges whether the resulting tool is being built and deployed in a trustworthy way.

| SynTRUST measure | Closest FUTURE-AI recommendation |
|---|---|
| Th1 Minimum test set size, Th2 Multi-metric reporting, Th3 Multiple runs, Th6 Significance testing | G4 |
| Th4 Fair baseline comparison | G4 (benchmarking against reference methods) |
| Th5 Principled benchmark definition (heterogeneous, no leakage) | G4, Un3 |
| R1 Detailed reporting of design decisions | T2 |
| R2–R4 Public dataset, code, weights | T2, Un2 |
| U1 Usability on a clinical downstream task | G4, Us5 (technical precursor) |
| U3 Clinician observer study | Us4, E2 |
| S1 Real-world representative data | R2 |
| S2 Multi-dataset, S3 Multi-centre evaluation | Un3 |
| S5 Downstream robustness to simulated shifts | R3 |
| Te2 Bias awareness, Te4 Fairness variation | F1, F3 |
| Te3 Hallucination tendency | T3 (output quality control), R3 |
| Te5 Privacy preservation testing | G2 |
