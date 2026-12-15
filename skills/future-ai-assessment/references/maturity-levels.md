# Technology maturity: ML-TRL levels and FUTURE-AI compliance expectations

FUTURE-AI rates every recommendation separately for **research / proof-of-concept** tools and **deployable** tools. Its glossary (arXiv 2309.12325v3, appendix table 1) ties these to technology readiness:

- **Proof-of-concept AI**: developed at a low machine learning technology readiness level (ML-TRL 1–4) to show the feasibility of a new AI method or concept.
- **Deployable AI**: developed at a high technology readiness level (TRL 5–9) and intended for clinical deployment.

The level scale is the Machine Learning Technology Readiness Levels framework (MLTRL) of Lavin et al., *Nature Communications* 2022;13:6039. Level names below are MLTRL's. The "medical AI indicators" are this skill's heuristics for recognising a level from a paper, report or model release. They are not part of FUTURE-AI or MLTRL, so present any level you assign as an estimate with the evidence behind it.

## Contents

1. The levels
2. Assigning a level
3. Choosing the FUTURE-AI compliance column
4. Stage-appropriate expectations
5. Maturity summary to report

## 1. The levels

| Level | MLTRL name | What it means (MLTRL, condensed) | Medical AI indicators (heuristic) | FUTURE-AI column |
|---|---|---|---|---|
| 0 | First principles | Literature, theory, data understanding; no working model yet | Idea, grant proposal, study protocol, data access requests | Design-phase items only |
| 1 | Goal-oriented research | Low-level experiments on model properties, with sample or even synthetic data | Early experiments, toy or small convenience datasets, method papers on public benchmarks | Research |
| 2 | Proof of principle | Active research and development in testbeds or simulated data close to real conditions; research requirements with verification and validation steps | Method paper with internal validation on realistic data; ablations | Research |
| 3 | System development | Prototype-calibre code: tested, documented, interoperable | Released research code with tests and documentation, reproducible pipeline | Research |
| 4 | Proof of concept | Demonstration in a real scenario on real, representative data; first contact with stakeholders outside research and development | Retrospective study on real clinical data, ideally multi-centre or externally validated; clinician-defined task | Research |
| 5 | ML capability | A specific capability, beyond an isolated model; hand-off from research and development toward product | Clinical capability defined with users; external validation; intended use and users specified; product planning | Deployable |
| 6 | Application development | Product-calibre software, specifications, APIs, test coverage; explanations validated with end users if needed | Clinical software with QMS-style development, usability and explanation studies, risk management | Deployable |
| 7 | Integrations | Integration into existing production systems; scenario and data-slice tests, risk quantification | Integration with PACS, EHR or hospital IT; silent or shadow-mode runs; local validation | Deployable |
| 8 | Flight-ready | Works in final form under expected conditions; deployment tests (A/B, shadow, canary); CI/CD stress testing | Prospective clinical validation, pivotal study, regulatory submission or clearance (eg, CE marking under MDR, FDA 510(k) or De Novo) | Deployable |
| 9 | Deployment | In routine use with monitoring of data quality, concept and data drift, and continuous evaluation | Marketed or in clinical routine; post-market surveillance, audits, drift monitoring, updates | Deployable |

MLTRL treats the readiness of a system as the lowest level of its components, and allows switchbacks (eg, from level 4 back to 2) when problems surface. Apply the same idea: a model with level-8 code but level-2 evidence of clinical validity is not level 8.

## 2. Assigning a level

1. Collect the evidence: data used (toy, public benchmark, retrospective clinical, prospective), validation (internal, external, multi-site, prospective, randomised), software state (research code, tested prototype, product), integration, regulatory status, deployment and monitoring.
2. Start from the highest level whose indicators are clearly met, then lower it to the weakest essential component: clinical evidence, software, data or integration.
3. When the evidence spans two levels, report a range (eg, "ML-TRL 3–4") and say what would move it up.
4. Regulatory clearance strongly suggests level 8 or higher; absence of clearance does not cap a research tool's scientific quality.
5. If the user states the intended stage, use it as given, and add your estimate only if the evidence disagrees.

## 3. Choosing the FUTURE-AI compliance column

- **ML-TRL 0**: only design-phase recommendations apply (F1, Un1, Un2, R1, E1, Us1, G1, G6, G7, T1). Assess them as plans.
- **ML-TRL 1–4**: use the **Research** column. 13 items are highly recommended (++): F1, Un1, Un3, T2, Us1, R1, R2, R3, E1, G1, G2, G3, G4.
- **ML-TRL 5–9**: use the **Deployable** column. 26 items are highly recommended; only F2, Un2, E2 and G7 stay recommended (+).
- **Transition projects** (eg, a level-4 tool being prepared for a trial or regulatory submission): score against the Research column, then list what the Deployable column will add. FUTURE-AI encourages researchers to adopt as many recommendations as possible early, to ease the move to clinical practice.

## 4. Stage-appropriate expectations

Not every gap is equally serious at every stage:

| Situation | How to label an unmet item |
|---|---|
| Highly recommended (++) at the tool's stage | **Gap (priority)** |
| Recommended (+) at the tool's stage | **Gap (secondary)** |
| Recommended (+) for research and the item belongs to deployment (Un4, T3, T4, T5, T6, Us3, G5 for a research tool) | **Not expected yet**: note what will be needed later, do not count as a deficiency |
| Not applicable for a stated reason (eg, E2 when E1 found explanations unnecessary) | **Not applicable** with the reason |

## 5. Maturity summary to report

Report maturity in this form (without the quote markers); it is the skill's own summary, not an official FUTURE-AI score:

> Estimated maturity: ML-TRL [n or range] — [one-line justification]
> FUTURE-AI column applied: Research | Deployable
> Highly recommended items addressed: [a] of [13 or 26] (partially: [p])
> All recommendations addressed: [b] of [applicable n] (not applicable: [k]; not expected yet: [m])
> Readiness blockers for the next level: [the few items that would move the tool up]

FUTURE-AI defines no numeric score, readiness index or pass mark, and an assessment with this skill confers no certification. Never call a tool "FUTURE-AI compliant" or "FUTURE-AI certified". Say instead which recommendations the evidence shows are addressed.
