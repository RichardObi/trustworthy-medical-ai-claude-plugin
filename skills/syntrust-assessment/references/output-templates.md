# Output templates for SynTRUST work

Status values: **Met**, **Partially met**, **Not met**, **Not reported**, **Not applicable**. Keep the full 26-row table in assessments; partial tables hide gaps. When a paper-comparable binary is needed, Met = ✓, everything else except Not applicable = ✗.

Each template below is shown as a quoted block (lines starting with ">"). Reproduce its structure in your output without the quote markers.

## Contents

1. Appraisal of a study (paper, preprint, thesis chapter, technical report)
2. Evaluation design for a planned study
3. Audit of a released generative model or synthetic dataset
4. Meta-analysis or systematic review extraction
5. Peer-review comments
6. Pre-submission self-check for authors

## 1. Appraisal of a study

> # SynTRUST appraisal: [short title] ([first author] [year])
>
> Source assessed: [citation; version; sections, supplements, code and data links checked]
> Study type: [generative model | synthetic data | adversarial training | metric | other] — [task, modality, anatomy]
> Scope note: [in original scope | adapted to DATA TYPE (adapted readings from the applications reference)]
> Assessed by: Claude using the syntrust-assessment skill, [date]. Evidence-based reading of the source only.
>
> ## Summary
> Essential: [a] of 6 met · Desirable: [b] of 8 met · Recommended: [c] of 12 met   (partially met: [p]; not applicable: [n])
> [3–5 sentences: how far the claims can be trusted, the strongest evidence, the most consequential gaps]
>
> ## Measures
> | ID | Measure | Rating | Status | Evidence (location: short quote or paraphrase) | What would close the gap |
> |---|---|---|---|---|---|
> | Th1 | Minimum test set size | Essential | ... | ... | ... |
> ... all 26 rows in order Th1–Th8, R1–R4, U1–U4, S1–S5, Te1–Te5 (every measure appears, including Te1, even when its reading is interpretive) ...
>
> ## Trustworthy synthetic data profile (if the study produces synthetic data)
> Fidelity · Diversity · Condition adherence · Utility · Privacy · Fairness: [evidenced | partly | not evidenced], one line each
>
> ## Implications for the claims
> [Which conclusions are well supported, which are fragile and why (eg, single split, no quality–utility link)]
>
> ## Caveats
> - A paper shows what was reported; "Not reported" is not proof of "not done".
> - Counts per rating tier are a summary, not an official SynTRUST score.
>
> Framework: Osuala R, et al. Data synthesis and adversarial networks: A review and meta-analysis in cancer imaging. Medical Image Analysis 2023, volume 84, article 102704 (SynTRUST).

## 2. Evaluation design for a planned study

> # SynTRUST-aligned evaluation plan: [study]
> Goal of synthesis: [augmentation | translation | privacy-preserving sharing | ...]; downstream task(s): [...]
>
> | ID | Measure | Rating | Planned design | Data, metric or tool | Feasible now? | Notes |
> |---|---|---|---|---|---|---|
> ... all 26, essential first ...
>
> Priorities: tier every planned experiment as must (essential measures), should (desirable) or could (recommended), and give an execution order.
> Anticipated reviewer objections and controls: eg, identity or input-copy baseline and an autoencoder reconstruction ceiling for translation; checks that the chosen metrics respond to known degradations; negative controls (normal or benign cases, other datasets); a reader-study arm with real images, synthetic images and inputs only.
> Data splits: patient-level; test-set construction strategy (Th5); external or per-centre sets (S3); size the locked test set with a power or precision calculation for the main comparison (Th1's 30 patients is a floor, not a target)
> Metrics: fidelity, diversity, condition adherence, utility, privacy, fairness (see the synthetic data evaluation reference)
> Statistics: seeds or folds (Th3), tests or CIs (Th6)
> Releases: data, code, weights (R2–R4), with licences
> Risks and fallbacks: what to do if a measure cannot be met, and how to report it

## 3. Audit of a released generative model or synthetic dataset

> Artefact: [model zoo entry | repository | Hugging Face card | synthetic dataset], [where it is published], [version], [date accessed]
> Licence (code, weights, synthetic data) and training-data terms: [...]
> Linked publication(s): [...]

Then the 26-row table, marking what the release itself enables or documents. R1–R4 and Te1, Te5 are central. Te5 matters more for public synthetic datasets: note whether memorisation was tested. List questions for the maintainers about anything you cannot verify.

## 4. Meta-analysis or systematic review extraction

One row per study; fix the codebook first and calibrate on two or three studies from `calibration-examples.md`.

> study_id, citation, doi, year, study_type, modality, anatomy, task, generator_family,
> Th1, Th2, R1, U1, S1, Te1, Th3, Th4, Th5, R2, R3, U2, S2, Te2, Th6, Th7, Th8, R4, U3, U4, S3, S4, S5, Te3, Te4, Te5,
> evidence_[ID] (one per measure, short quote and location),
> n_essential_met, n_desirable_met, n_recommended_met, n_not_applicable, notes, rater, date

Codes: `M` met, `P` partially met, `N` not met, `NR` not reported, `NA` not applicable. Report per-measure frequencies (denominator excludes NA) and the paper-comparable binary for the 14 essential and desirable measures, so results can be compared with the original meta-analysis (Th3 8/16, Th5 9/16, R2 7/16, R3 11/16, U2 11/16, S2 7/16, Te2 15/16 negative). Recommend double rating of a sample with Cohen's kappa.

## 5. Peer-review comments

- **Major**: unmet essential measures, and unmet desirable measures that directly weaken a stated claim (eg, a claimed improvement from a single split: Th3; claimed realism without any link to utility: U2).
- **Minor**: other desirable measures and recommended measures that would strengthen the paper.
- For each comment: measure ID, what is missing, why it matters for *this* claim, and a concrete request (an analysis, a table, a release).
- Acknowledge strengths, and do not ask for every recommended measure: prioritise.

## 6. Pre-submission self-check for authors

A compact checklist the authors can tick before submission: essential measures first, then desirable, with "where in the manuscript" pointers. End with suggested sentences for the limitations section for any unmet measure, so reviewers see the authors are aware of the gap.
