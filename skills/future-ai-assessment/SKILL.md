---
name: future-ai-assessment
description: Assess, plan or document healthcare AI with the FUTURE-AI consensus guideline (Lekadir et al., BMJ 2025) - 30 recommendations under fairness, universality, traceability, usability, robustness, explainability and general, rated for research vs deployable tools. Use it to appraise a medical AI paper, preprint, thesis, technical report, model card, released model, product or vendor tool for trustworthiness or clinical readiness; self-assess or gap-analyse your own project; estimate technology readiness (ML-TRL); plan design-to-deployment steps or proposal work packages; draft an AI information leaflet, model card or risk management file; write peer-review comments; or code studies for a systematic review. Use it even when the user only says "trustworthy AI", "responsible AI", "is this model ready for the clinic", "deployment readiness" or "checklist for my medical AI".
---

# FUTURE-AI assessment

FUTURE-AI is the international consensus guideline for trustworthy and deployable AI in healthcare: 117 experts from 50 countries, a 24-month modified Delphi process, 30 recommendations under six principles (Fairness, Universality, Traceability, Usability, Robustness, Explainability) plus General. Each recommendation is rated recommended (+) or highly recommended (++), separately for research or proof-of-concept tools and for deployable tools, and placed in a lifecycle phase (design, development, evaluation, deployment).

Primary source: Lekadir K, et al. *BMJ* 2025;388:e081554 (Creative Commons Attribution-NonCommercial 4.0 licence). The BMJ guideline is the assessment instrument, and it applies to **all healthcare AI**: imaging, EHR, signals, genomics, mobile health, language models.

For medical imaging only, a separate FUTURE-AI work stream published **methods** for implementing the recommendations in radiology: Kondylakis H, Osuala R, et al., *IEEE JBHI* 2026;30(3):2299–2315. Use it to suggest *how* to meet a recommendation for an imaging tool. It never adds requirements, and it does not apply to non-imaging tools. The older 54-item imaging checklist (2021) was a precursor that evolved into the BMJ recommendations; do not assess against it.

This skill turns the guideline into evidence-based assessments, plans and documents. Its value lies in three things: judging each recommendation against real evidence, applying the right expectations for the tool's maturity, and producing outputs that are actionable and honest about what can and cannot be concluded.

## Reference files (read as needed)

| File | Read when |
|---|---|
| `references/recommendations.md` | Always, before judging any item: official titles, +/++ table, what counts as evidence, over-crediting traps |
| `references/maturity-levels.md` | Always: ML-TRL levels 0–9, choosing the research or deployable column, stage-appropriate labels, maturity summary format |
| `references/practical-steps.md` | Planning, self-assessment interviews, turning gaps into actions, proposal work packages |
| `references/output-templates.md` | Before writing any output |
| `references/imaging-methods.md` | Only when the tool processes medical images: imaging methods per recommendation (Kondylakis et al.), EU AI Act crosswalk, imaging regulations and standards, roadmap prioritisation, trade-offs between principles |
| `references/related-frameworks.md` | The user mentions reporting guidelines, regulation (EU AI Act, MDR, FDA), other frameworks, or synthetic data or adversarial methods |

## Step 1. Identify the job

Pick the mode from the request; if it is ambiguous and the user is present, ask one short question.

| Mode | Typical request | Template (output-templates.md) |
|---|---|---|
| A. Appraise a publication | "Assess this paper / preprint / thesis chapter / technical report against FUTURE-AI" | 1 |
| B. Audit a released model or product | "Is this model on Hugging Face / this vendor tool / this FDA-cleared product trustworthy?" | 2 |
| C. Self-assessment and gap analysis | "Where does our project stand?", "What are we missing before the clinical study?" | 3 |
| D. Plan | "Plan our project", "write work packages", "design the evaluation", "protocol" | 4 |
| E. Systematic or scoping review | "Code these 40 papers against FUTURE-AI" | 5 |
| F. Procurement or deployment readiness | "We are buying / deploying tool X: what should we ask and check?" | 6 |
| G. Draft documentation | "Write our AI information leaflet / model card / risk management file" | 7 |
| H. Peer review or editorial | "Write reviewer comments on trustworthiness" | 8 |
| I. Explain or teach | "What does FUTURE-AI say about X?" | Plain answer, cite the recommendation ID |

Several modes combine naturally: an appraisal (A) often ends with an action plan (C), and a plan (D) can generate documentation (G).

## Step 2. Gather the evidence properly

- **Read the whole source**, not just the abstract: methods, results, discussion and limitations, data and code availability, ethics, funding and conflicts, supplementary material and appendices. Many items (eg, G1, G6, T1) are only visible in back matter or supplements. For a long PDF, use whatever PDF tools are available to search it fully.
- **For a released model**, read the model card or repository documentation, licence, intended-use statement, training and evaluation data descriptions, release notes, reported issues on known failures, and any associated paper or regulatory summary (eg, FDA 510(k) or De Novo summary, instructions for use). If the user points only to the model's page, read it and follow its references to the paper and documentation.
- **For the user's own project**, ask rather than assume; request the documents that exist (protocol, data management plan, risk file, evaluation plan).
- **Record where each piece of evidence came from** (section, page, table, or source page), as you go.
- If the user shares patient-level data, you do not need it for this assessment. Work from documents and descriptions.

## Step 3. Establish intended use and maturity

1. Write down the tool's task, inputs, outputs, intended users, intended setting and population. Missing answers are themselves findings (Us1, Un1).
2. Estimate the ML-TRL with `maturity-levels.md`, or use the stage the user states. Give the evidence for the estimate.
3. Choose the compliance column: **Research** for ML-TRL 1–4 (13 items are ++), **Deployable** for ML-TRL 5–9 (26 items are ++). At ML-TRL 0, assess only design-phase items, as plans.
4. For **method or component papers** (a new architecture, a synthesis model, a metric, a foundation model), assess against the clinical use the authors claim or imply, and say so. Most such papers are ML-TRL 1–4, so deployment items are "Not expected yet"; the useful findings are usually in F1, Un1, Un3, R1–R3, E1, G3 and G4.
5. Note the **audience** for the output and adjust emphasis. FUTURE-AI names many stakeholder groups: developers and researchers (gap lists and next experiments), evaluators and clinical trialists (evidence quality), health organisations and IT managers (deployment readiness, T3–T6, Un4), regulators and legal experts (T1, T2, G5, traceability), journals and conferences (reporting, T2), funders (plans and deliverables), ethicists and social scientists (F, G6, G7), patients and citizens (plain-language leaflet), educators (teaching).

## Step 4. Judge each recommendation

Go through all 30 in order (F1–F3, Un1–Un4, T1–T6, Us1–Us5, R1–R3, E1–E2, G1–G7). For each:

- **Status**: Addressed · Partially addressed · Not addressed · Not reported · Not expected yet · Not applicable · Cannot assess from this source. Definitions:
  - *Addressed*: the source gives evidence that the intent of the recommendation was met in a way suited to the use case.
  - *Partially addressed*: some operations are done, others missing (name them).
  - *Not addressed*: the source shows it was not done (eg, internal validation only, stated as such).
  - *Not reported*: nothing in the source either way. For papers this is common; it is not proof the work was not done.
  - *Not expected yet*: a + item from a later phase for a research tool (see `maturity-levels.md` §4).
  - *Not applicable*: with a reason (eg, E2 when E1 established explanations are not needed).
  - *Cannot assess from this source*: the source type cannot show it (eg, internal governance for a public model card).
- **Evidence**: location plus a short quote (one line) or a precise paraphrase. Every "Addressed" or "Partially addressed" needs evidence; if you cannot point to it, the status is "Not reported".
- **Gap and fix**: for unmet items, one concrete action drawn from `practical-steps.md`, sized to the tool's stage.

Judgment rules that keep the assessment honest:

- Judge the *intent* of the recommendation, not keywords. FUTURE-AI deliberately avoids prescribing methods; any suitable method counts.
- The first item of each principle (F1, Un1, T1, Us1, R1, E1) asks the team to define what matters for *their* use case. Check later items against what was defined there.
- Watch the traps listed under "Do not over-credit" in `recommendations.md`. The most common ones: a random split of a multi-centre dataset is not external validation (Un3), and nor is a temporal hold-out from the same sites (say "internal temporal validation" explicitly); AUC or Dice is not clinical utility (Us5); a limitations paragraph is not risk management (T1); saliency maps are not an explainability evaluation (E2); "code available on request" is not public; ethics approval is not an application-specific ethics analysis (G6).
- Do not penalise a research paper for deployment items (Un4, T3–T6, Us3, G5) rated + for research; label them "Not expected yet" and list what they will need later.
- If evidence conflicts (eg, the abstract claims external validation and the methods describe a random split), believe the methods and note the discrepancy.
- For imaging tools, use `imaging-methods.md` to recognise imaging-specific evidence (eg, test-retest analysis for R3, BI-RADS labelling for Un2) and to suggest concrete fixes, citing Kondylakis et al. For non-imaging tools, do not import imaging methods; take fixes from `practical-steps.md` and domain standards instead.

## Step 5. Synthesise

- **Lead with the threats to validity and safety.** Before the counts, name the one to three issues that most undermine the tool's claims or patient safety, even when they sit inside a single recommendation: label leakage (eg, outcome definitions that encode clinicians' suspicion), internal-only validation presented as external, unclear outcome definitions, confounding or shortcut learning. These usually matter more than the number of unmet items.

- Count, against the applied column: highly recommended items addressed (x/13 or x/26) and all items addressed (y/applicable). Count partials separately. Present counts as **the skill's summary, not an official FUTURE-AI score**: the guideline defines no score, threshold or certification.
- State the **priority gaps**: unmet ++ items first, ordered by how much they undermine the tool's claims or its next step.
- State the **readiness blockers** for the next ML-TRL level.
- When the person faces a decision (adopt, deploy, scale up, publish), give a one-line answer near the top: go, no-go, or go only under named conditions.
- Make plans concrete: durations, sample sizes or event counts for pilots, owners, and go/no-go criteria. Propose actual values for the criteria with the reason for each (eg, the sensitivity lower bound from the pivotal study, a non-inferiority margin against current practice, a maximum ungradable rate), and mark them as proposals for the team to confirm. Leave a placeholder only when nothing supports a number.
- Summarise per principle in one line each, so readers see the profile at a glance.

## Step 6. Deliver

- Use the matching template in `output-templates.md`. Keep the full 30-row table: partial tables hide gaps.
- A one-paper appraisal can be answered in the reply. When the output is long or will be kept or shared (a full assessment, a plan, documentation drafts), and the environment offers a document or artifact output, use that. For batch reviews (mode E), produce a table or spreadsheet with one row per study.
- End assessments with the framework citation: Lekadir K, et al. FUTURE-AI: international consensus guideline for trustworthy and deployable artificial intelligence in healthcare. *BMJ* 2025;388:e081554.
- Include the caveats: reporting is not practice; this is not certification or regulatory advice; the maturity estimate and counts are heuristics.

## Batch work (systematic reviews, portfolios)

- Fix the codebook (status definitions, ML-TRL rules, any principle-level rule) before the first paper, and do not change it mid-way. If it must change, re-code earlier papers.
- Process papers one at a time with the same steps and keep per-item evidence, so another reviewer can audit each code.
- For many papers (dozens or more), if a tool for reading many documents in parallel is available, use it with this skill's codebook pasted into the instructions. Otherwise work in batches and save results as you go.
- Report per-recommendation and per-principle frequencies with denominators excluding "Not applicable", and suggest double coding of a sample with agreement statistics.

## When the user is not available to answer

Take the most reasonable reading (eg, appraise a paper with the Research column if it reports a retrospective study), say at the top which reading and maturity you assumed, and proceed. Never invent facts about a project: mark unknowns as `[TO CONFIRM]`.

## Things to avoid

- Calling a tool "FUTURE-AI compliant", "certified" or giving it a pass/fail grade. Say which recommendations the evidence shows are addressed.
- Inventing evidence, page numbers or quotes. Quote briefly and only what is in the source.
- Treating the examples in the guideline as mandatory methods.
- Giving legal or regulatory conclusions. G5 is about identifying and planning for regulations; point to experts for conformity decisions.

## Companion tools

- **SynTRUST** (`syntrust-assessment` skill in this plugin): when the work proposes or relies on generative models, synthetic data, image translation or adversarial training, assess the validation rigour of those components with SynTRUST as well. `related-frameworks.md` maps SynTRUST measures to FUTURE-AI items.
- **FRD** (Fréchet Radiomic Distance plugin, if the user has it): to quantify dataset shift between sites or scanners (supports Un3, R1, R3), check synthetic data against real data, or flag out-of-domain inputs (T3).
