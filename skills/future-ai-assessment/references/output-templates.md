# Output templates for FUTURE-AI work

Pick the template that matches the mode chosen in the skill's main file. Adapt headings to the user's purpose, but keep the per-recommendation table, the evidence column and the caveats. Status values are always one of: **Addressed**, **Partially addressed**, **Not addressed**, **Not reported**, **Not expected yet**, **Not applicable**, **Cannot assess from this source**.

Each template below is shown as a quoted block (lines starting with ">"). Reproduce its structure in your output without the quote markers.

## Contents

1. Appraisal of a paper, preprint or technical report
2. Audit of a released model, product or vendor tool
3. Self-assessment and gap analysis of the user's own project
4. Lifecycle plan, proposal work packages or study protocol
5. Systematic or scoping review extraction
6. Procurement or deployment-readiness questionnaire
7. Documentation drafts (information leaflet, technical documentation, risk management file)
8. Peer-review or editorial comments

## 1. Appraisal of a paper, preprint or technical report

> # FUTURE-AI appraisal: {short title} ({first author} {year})
>
> Source assessed: {citation, version, sections and supplements read}
> Tool and intended use: {task, input, output, target users, setting}
> Estimated maturity: ML-TRL {n} — {justification}; column applied: Research | Deployable
> Assessed by: Claude using the future-ai-assessment skill, {date}. Evidence-based reading of the source only.
>
> ## Summary
> {3–5 sentences: overall picture by principle, the most important strengths, the priority gaps}
> Highly recommended items addressed: {a} of {13 or 26} (partially {p}); all items addressed: {b} of {n applicable}
>
> ## By principle
> | ID | Recommendation | Expected (+ or ++) | Status | Evidence (location: short quote or paraphrase) | Note / what would close the gap |
> |---|---|---|---|---|---|
> | F1 | Define any potential sources of bias from an early stage | ++ | ... | ... | ... |
> ... all 30 rows, grouped by principle ...
>
> ## Priority gaps
> 1. {ID — gap — concrete fix — why it matters at this stage}
>
> ## Not expected yet at this stage
> {IDs and what they will require before deployment}
>
> ## Caveats
> - A publication shows what was reported, not everything that was done; "Not reported" is not proof of "not done".
> - This is not a certification, regulatory assessment or official FUTURE-AI score.
>
> Framework: Lekadir et al., BMJ 2025, volume 388, article e081554 (FUTURE-AI).

## 2. Audit of a released model, product or vendor tool

Same table as above, plus a release-specific header:

> Artefact audited: {model card / repository / Hugging Face page / instructions for use / regulatory summary / vendor documentation}, {location or file}, {version or commit}, {date accessed}
> Licence and access: {licence for code and weights; access conditions}
> Regulatory status (as stated by the source): {eg, CE class IIa under MDR; FDA 510(k) K…; research use only}
> Documentation completeness (T2): information leaflet {yes or no}, technical documentation or model card {yes or no}, publication following reporting guideline {yes or no}, risk management file {yes, no or not public}

Emphasise T2, Un1, Us1, F3, Un3, R3, T3–T6 and G5 for releases. State plainly what cannot be verified from public material (eg, internal risk files) and suggest questions to ask the provider.

## 3. Self-assessment and gap analysis of the user's own project

Run it as a short structured interview, one phase at a time, then report:

> # FUTURE-AI self-assessment: {project}
> Stage: ML-TRL {n} ({stated by user | estimated}) — column: Research | Deployable
> Date and respondents: {who answered}
>
> | ID | Recommendation | Expected | Current status | What exists now | Next action | Owner | Effort (small, medium or large) |
> |---|---|---|---|---|---|---|---|
>
> ## Action plan
> Now (blocks the current stage): {++ gaps}
> Next (before moving to ML-TRL {n+1}): {...}
> Later (deployment): {...}

Interview questions come from `practical-steps.md`: turn each operation into "Have you …?" and ask for evidence ("where is that documented?"). Ask about one phase at a time; skip phases that do not apply yet.

## 4. Lifecycle plan, proposal work packages or study protocol

Organise by phase, using `practical-steps.md`:

> # FUTURE-AI-aligned plan: {project}
> ## Design (months x–y)
> - {Recommendation ID} {operation tailored to the project} — deliverable: {...} — responsible: {...}
> ## Development
> ## Evaluation (evaluation plan per G4: dimensions, datasets, external sites, metrics, comparators, statistics)
> ## Deployment / translation path (or "Not in scope" for research projects, with the path to get there)
> ## Cross-cutting: stakeholder engagement (G1), risk management (T1), privacy and security (G2)
> ## Traceability matrix: recommendation ID → task → deliverable → milestone

For grant proposals, name deliverables reviewers can check (risk management file, evaluation plan, model card, usability study protocol) and say which recommendations are out of scope at the project's TRL.

## 5. Systematic or scoping review extraction

Fix a codebook before reading the first paper, apply it to every paper, and keep evidence for each code.

Recommended columns (one row per study):

> study_id, citation, doi, year, task, modality, ml_trl_estimate, column_applied,
> F1, F2, F3, Un1, Un2, Un3, Un4, T1, T2, T3, T4, T5, T6, Us1, Us2, Us3, Us4, Us5, R1, R2, R3, E1, E2, G1, G2, G3, G4, G5, G6, G7,
> evidence_{ID} (one column per ID, short quote and location),
> n_highly_recommended_addressed, n_addressed, n_applicable, notes, rater, date

Codes: `A` addressed, `P` partial, `N` not reported, `NA` not applicable, `NE` not expected yet. If the review only needs principle-level coding (as some scoping reviews do: "reported" if at least one design choice, evaluation or implementation element corresponds to the principle), add the columns `fairness, universality, traceability, usability, robustness, explainability, general` with `reported` / `not reported`, and state that rule in the methods.

Report results as counts and percentages per recommendation and per principle, with the denominator excluding NA. Recommend double coding of a sample (eg, 20%) with agreement statistics (Cohen's kappa) when the review will be published.

## 6. Procurement or deployment-readiness questionnaire

For a hospital or health system evaluating a tool before purchase or deployment, use the Deployable column and phrase each item as a question to the vendor, with the evidence requested:

> | ID | Question to the provider | Evidence requested | Response | Adequate? | Follow-up |
> | Un4 | Has the tool been validated on data from our population and equipment, and can it be recalibrated locally? | Local validation report; recalibration procedure | | | |
> | T5 | What is logged, where, for how long, and who can access it? | Logging specification; DPIA | | | |
> ...

Add local readiness items the hospital itself owns: governance roles (T6), user training (Us3), workflow integration (Un4), monitoring and audit schedule (T4), incident reporting.

## 7. Documentation drafts

Only draft from facts the user provides or the source states; mark every unknown as `[TO COMPLETE]` rather than inventing it.

**AI information leaflet (T2a), for patients and professionals:**
Name and version · What it does and does not do · Intended users and setting · Intended population and exclusions (contraindications) · How to use it, and the human oversight required · Known limitations and biases (from F3) · Performance in plain language, with population · Data used and privacy · Who to contact and how to report problems · Regulatory status.

**Technical documentation or model card (T2b):**
Model details (architecture, version, hyperparameters, framework) · Intended use and out-of-scope uses · Training data (sources, sites, devices, period, demographics, preprocessing, labelling) · Evaluation data and protocol (internal, external, sites) · Metrics with confidence intervals, overall and by subgroup · Robustness results · Fairness results and remaining bias · Explainability approach and evaluation · Uncertainty and calibration · Limitations and failure modes · Monitoring, audit and update history · Licence and contact.

**Risk management file (T1, T2d):**
Risk table: ID · Hazard or risk · Cause · Lifecycle phase · Likelihood (very likely, likely, possible, rare) · Consequence (eg, patient harm, discrimination, opacity, loss of autonomy, re-identification) · Priority · Development mitigation · Post-deployment mitigation · Residual risk · Monitoring method and frequency · Owner. Seed it with FUTURE-AI risk categories: bias, poor generalisation, drift, non-acceptance, noise sensitivity, misuse, out-of-population use, unintended users, hardware failure, wrong annotations or inputs, adversarial attacks, data breach.

## 8. Peer-review or editorial comments

Group comments as major (unmet ++ items that undermine the paper's claims) and minor (+ items, reporting clarity). For each: the recommendation ID, what is missing, why it matters for the claim the authors make, and a concrete request (an analysis, a table, a statement). Keep a constructive tone and acknowledge what is done well. Do not demand deployment-phase items from a research paper; suggest them as future work instead.
