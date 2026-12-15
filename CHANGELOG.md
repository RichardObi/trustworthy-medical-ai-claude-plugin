# Changelog

## 1.0.13

1.0.12 was refused for a new web address because its own changelog entry quoted two of the patterns it had removed. The entry is now worded in plain language. Carries all changes of 1.0.6 to 1.0.12.

- **Manifest:** version 1.0.13.

## 1.0.12

1.0.11 was still refused for a new web address. Text that left code blocks in 1.0.7 also contained tokens with slashes and colons that can read as paths or addresses (abbreviations for yes or no and for sizes, fractions of recommendations, seeds or folds, and journal citations that join year, volume and article number with punctuation). They are now written out in words. Carries all changes of 1.0.6 to 1.0.11.

- **Manifest:** version 1.0.12.

## 1.0.11

1.0.10 was still refused for a new web address. The check compares each file with its live version, and the description page's file list named the reference files outside a code block for the first time. They are now listed without their file extension. Carries all changes of 1.0.6 to 1.0.10.

- **Manifest:** version 1.0.11.

## 1.0.10

1.0.9 was still refused for a new web address. The check ignores code blocks, so three file names that 1.0.5 had only inside code blocks counted as new addresses once the blocks were removed (a name ending in .md reads like a domain). The description page and the SynTRUST templates now describe those files in words. Carries all changes of 1.0.6 to 1.0.9.

- **Manifest:** version 1.0.10.

## 1.0.9

1.0.8 was still refused for a new web address. Once the templates were no longer code blocks, their placeholders in angle brackets (such as a single-letter one that reads as a link tag) became ordinary text. Placeholders are now written in square brackets. Carries all changes of 1.0.6 to 1.0.8.

- **Manifest:** version 1.0.9.

## 1.0.8

1.0.7 was refused because an update may not add web addresses that the live version does not have. The description page no longer links to the directory listings; 1.0.8 otherwise carries all changes of 1.0.6 and 1.0.7.

- **Manifest:** version 1.0.8.

## 1.0.7

Formatting for the directory's update check, which does not accept text changes to a published plugin that contains code blocks. 1.0.6 was refused for that reason; 1.0.7 carries its changes. The content is unchanged.

- **No code blocks:** the output templates and the maturity summary are shown as quoted blocks, with a note to reproduce them without the quote markers; the description page lists the plugin's files as a list.
- **Manifest:** version 1.0.7.

## 1.0.6

First update after publication, from a test run on new papers and a released model.

- **Released versions:** when auditing a released model or synthetic dataset, both skills now check that the release is the version the paper evaluated, and say so when it is not. Results about a different version count as partial evidence only.
- **Error bars:** SynTRUST Th3 now says that error bars of unstated meaning (runs, folds or test cases) are Partially met at most.
- **Triggering:** the FUTURE-AI skill's general phrases ("trustworthy AI", "responsible AI", "deployment readiness") now apply to health and medical tools only.
- **Listing:** a shorter description, so the directory shows it in full.
- **Manifest:** version 1.0.6.

## 1.0.5

File paths for the directory's policy check. The assessment content and behaviour are unchanged.

- **Skill files name their reference files by full path** (`references/…`), so every file name resolves from the skill file's own folder. Short names that pointed nowhere from there were read as broken links.
- **Manifest:** version 1.0.5.

## 1.0.4

Reorganisation for the directory's policy check, which still flagged the two skill files in 1.0.3. The assessment content and behaviour are unchanged.

- **Three passages moved out of each skill file into their own reference files,** each listed in the skill's reference table: evidence from released models and availability checks (`checking-sources.md`), batch work (`batch-work.md`) and companion tools (`companion-tools.md`). The skill files now point to them.
- Two more words that are also program names reworded ("watch", "tie").
- **Manifest:** version 1.0.4.

## 1.0.3

Wording changes for the directory's policy check, which flagged only the two skill files in 1.0.2. The assessment content is unchanged.

- **Skill files:** output suggestions now name a document or a table; the batch-review advice says to include the codebook or measure definitions in a reading tool's instructions; "pass or fail" written out; long source documents described without naming a file format; the template column names its file in code formatting.
- **Manifest:** version 1.0.3.

## 1.0.2

Wording changes for the directory's policy check. The assessment content is unchanged.

- **Licence names written in full.** The check reads some two-letter abbreviations as program names, including the short forms of the Creative Commons licences. The skills and the description page now give the licences' full names, such as Creative Commons Attribution-NonCommercial 4.0.
- **Other abbreviations and a few words reworded** for the same reason: MRI sequence timing parameters and the craniocaudal mammography projection in the imaging methods guide, and the wording for image patches, model-level explanations and withdrawing a tool from use.
- **Description page:** the two framework citations are plain text with links instead of a code block.
- **Manifest:** version 1.0.2. The licence is given by the LICENSE file, so the manifest no longer repeats it.

## 1.0.1

Wording changes for the directory's policy check, which does not accept commands, setup steps or web addresses in a plugin's text. The assessment content is unchanged.

- **Getting the plugin:** the description page now points to Claude's plugin directory instead of listing commands.
- **Citations** in the skills are plain text (authors, journal, year, volume, pages) without DOIs, and arXiv numbers are written without a colon. The skills no longer give the consortium's web address.
- **Wording:** the skills no longer name plugin files or manifest fields, and phrases the check can read as downloads or web addresses are rephrased (for example webinars, online surveys and courses, feedback portal, programming interface).
- **Typography:** ampersands are written as "and", including in the reproduced SynTRUST definitions, whose wording is otherwise verbatim, where "for example" is also written without dots; "R&D" is spelled out.
- **Manifest:** version 1.0.1, with fewer link fields; the listing's links are kept by the directory.

## 1.0.0

First release.

- `future-ai-assessment` skill: all 30 BMJ 2025 recommendations with research/deployable compliance levels, evidence rules and over-crediting traps; ML-TRL 0–9 maturity estimation and stage-aware labels; practical steps by lifecycle phase (BMJ Tables 3–6); imaging-specific implementation methods following Kondylakis et al. (IEEE JBHI 2026), used only for imaging tools, with an EU AI Act crosswalk; templates for paper appraisal, model or product audit, self-assessment, lifecycle planning, systematic review coding, procurement questionnaires, documentation drafts (information leaflet, model card, risk management file) and peer review; a crosswalk to reporting guidelines, regulation and SynTRUST.
- `syntrust-assessment` skill: all 26 measures with official definitions and ratings, judging rules, and calibration on the authors' 16 rated studies, including a paraphrase of the authors' per-study reasons for close calls (from the comments in the arXiv v2 LaTeX source) and the judging rules derived from them; trustworthy synthetic data dimensions and metric families; scope and adaptation beyond imaging; templates for study appraisal, evaluation design, release audit, meta-analysis extraction, peer review and author self-check.
