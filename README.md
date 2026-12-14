# Trustworthy Medical AI for Claude: FUTURE-AI and SynTRUST

Two skills that let Claude assess, plan and document medical AI work against two peer-reviewed frameworks:

- **FUTURE-AI**: the international consensus guideline for trustworthy and deployable AI in healthcare. It has 30 recommendations under Fairness, Universality, Traceability, Usability, Robustness, Explainability and General, each rated for research or deployable tools ([Lekadir et al., *BMJ* 2025](https://doi.org/10.1136/bmj-2024-081554)).
- **SynTRUST**: the Synthesis Study Trustworthiness Test, 26 measures of thoroughness, reproducibility, usefulness, scalability and tenability for studies that propose generative models, synthetic data or adversarial training ([Osuala et al., *Medical Image Analysis* 2023](https://doi.org/10.1016/j.media.2022.102704)).

## What you can ask Claude

**FUTURE-AI (`future-ai-assessment`)**
- "Assess this paper / preprint / technical report against FUTURE-AI."
- "Is this model on Hugging Face, or this vendor's FDA-cleared tool, ready for clinical use? Audit its documentation."
- "Run a FUTURE-AI self-assessment of our project and give us an action plan before the clinical study."
- "Estimate the technology readiness level (ML-TRL) of our tool and tell us which recommendations we must meet at this stage."
- "Plan our project's design, development, evaluation and deployment phases" or "write FUTURE-AI work packages for our grant proposal".
- "Draft our AI information leaflet, model card and risk management file."
- "We're procuring tool X: what should we ask the vendor?"
- "Code these 40 studies against FUTURE-AI for our scoping review."
- "Write peer-review comments on the trustworthiness of this manuscript."

**SynTRUST (`syntrust-assessment`)**
- "Rate this diffusion model / GAN / image translation paper with SynTRUST."
- "Plan the evaluation of my synthetic MRI study so it meets the essential and desirable measures."
- "Audit this released generative model (or synthetic dataset)."
- "Rate these 30 synthetic data papers for our meta-analysis, comparable to the original SynTRUST analysis."
- "Check my manuscript before submission and suggest limitation sentences."
- "Apply SynTRUST, adapted, to this synthetic EHR / ECG / clinical text study."

## How the skills work

- **Evidence first.** Each recommendation or measure gets a status with a location and a short quote from the source. Claude distinguishes "not reported" from "not done", and it is calibrated not to over-credit. For example, a random split is not external validation, FID alone does not link quality to utility, and "code on request" is not public.
- **Stage-aware.** FUTURE-AI expectations depend on maturity. Claude estimates the ML-TRL level (0–9, after Lavin et al., *Nature Communications* 2022), applies the research (ML-TRL 1–4) or deployable (5–9) column, and labels later-phase items "not expected yet" instead of counting them as failures.
- **Calibrated.** SynTRUST judgments are anchored to the authors' own ratings of 16 studies in the original meta-analysis.
- **Faithful to the sources.** Official IDs, titles and ratings are kept. Anything the skills add (judging rules, ML-TRL indicators, adapted readings for non-imaging data, crosswalks) is labelled as the skill's guidance.
- **Honest about limits.** Summaries are counts, not official scores. Neither framework certifies anything, and an assessment is not regulatory advice.

## What's in the plugin

Each skill sits in its own folder under `skills/`, with its main instructions and a `references` folder of guides (named below without their file extension):

- **future-ai-assessment**
  - the skill's main instructions
  - `recommendations`: 30 recommendations, +/++ table, evidence rules, traps
  - `maturity-levels`: ML-TRL 0–9, research vs deployable, maturity summary
  - `practical-steps`: BMJ Tables 3–6: operations and examples by phase
  - `imaging-methods`: imaging-specific methods (Kondylakis et al., JBHI 2026), EU AI Act crosswalk
  - `output-templates`: appraisal, audit, self-assessment, plan, review, procurement, documentation
  - `related-frameworks`: reporting guidelines, regulation, SynTRUST crosswalk
  - `checking-sources`: evidence for released models and products
  - `batch-work`: systematic reviews and portfolios
  - `companion-tools`: SynTRUST and FRD
- **syntrust-assessment**
  - the skill's main instructions
  - `measures`: 26 measures, definitions, judging rules
  - `calibration-examples`: the authors' ratings of 16 studies
  - `synthetic-data-evaluation`: fidelity, diversity, condition adherence, utility, privacy, fairness
  - `applications`: scope, users, adaptation beyond imaging
  - `output-templates`: appraisal, design plan, audit, meta-analysis, review, self-check
  - `checking-sources`: availability checks and releases
  - `batch-work`: meta-analyses
  - `companion-tools`: FUTURE-AI and FRD

The plugin contains only instructions (Markdown) and a manifest (JSON). It has no server, runs no code of its own and collects no data. Claude reads the documents you give it, or public pages you point it to, with its usual tools. You do not need to share patient data for any of these tasks.

## Where to get it

Find **Trustworthy Medical AI: FUTURE-AI and SynTRUST** in Claude's plugin directory.

Works well with the **FRD: Fréchet Radiomic Distance** plugin. FRD computes radiomics-based distances between real and synthetic or multi-site image sets, which supports several SynTRUST and FUTURE-AI items.

## Citation

If you use these skills in research, please cite the frameworks:

- Lekadir K, et al., FUTURE-AI Consortium. FUTURE-AI: international consensus guideline for trustworthy and deployable artificial intelligence in healthcare. *BMJ* 2025;388:e081554. [doi:10.1136/bmj-2024-081554](https://doi.org/10.1136/bmj-2024-081554)
- Osuala R, Kushibar K, Garrucho L, Linardos A, Szafranowska Z, Klein S, Glocker B, Diaz O, Lekadir K. Data synthesis and adversarial networks: A review and meta-analysis in cancer imaging. *Medical Image Analysis* 2023;84:102704. [doi:10.1016/j.media.2022.102704](https://doi.org/10.1016/j.media.2022.102704)

Also used: Kondylakis H, Osuala R, et al. A review of methods for trustworthy AI in medical imaging: the FUTURE-AI guidelines. *IEEE J Biomed Health Inform* 2026;30(3):2299–2315. Osuala R, et al. Simulating dynamic tumor contrast enhancement in breast MRI using conditional generative adversarial networks. *J Med Imaging* 2025;12(S2):S22014. Lavin A, et al. Technology readiness levels for machine learning systems. *Nat Commun* 2022;13:6039.

## Licence and attribution

This plugin is released under the Creative Commons Attribution-NonCommercial 4.0 International licence.

- The FUTURE-AI content (recommendation titles, compliance ratings, and the adapted practical steps from Tables 2–6) is adapted from Lekadir et al., *BMJ* 2025;388:e081554, published under the Creative Commons Attribution-NonCommercial 4.0 licence. Changes: condensed, reorganised and annotated with assessment guidance.
- The SynTRUST content (principle names, measure IDs, ratings and definitions from Table 7, and the study ratings from Tables 8–9) is from Osuala et al., *Medical Image Analysis* 2023;84:102704, published under a Creative Commons Attribution licence. Changes: annotated with judging rules and calibration notes.
- The imaging methods guidance summarises, in the skill's own words and with citation, Kondylakis et al., *IEEE JBHI* 2026 (Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 licence); none of that paper's text or tables is reproduced.

FUTURE-AI is developed by the [FUTURE-AI Consortium](https://future-ai.eu). These skills are an independent implementation and do not replace the official guideline or the consortium's self-assessment checklist.

## Disclaimer

These skills support research appraisal, planning and documentation. They do not certify compliance with FUTURE-AI or SynTRUST, they are not a regulatory conformity assessment (EU AI Act, MDR, FDA), and they are not legal or medical advice.
