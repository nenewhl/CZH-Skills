---
name: czh-skills
description: CZH research skill set for Arabidopsis m6A epitranscriptomics. Use when the user asks for CZH Skills, CZH绘图, CZH写作, 才智赫, Arabidopsis m6A, plant m6A mechanisms, CPSF30-L, ECT12, ECT8, caRNA m6A-seq, heterochromatin regulation, transcript nuclear export, RNA stability, salt stress response, thesis/report polishing, Nature-style academic writing, mechanism schematics, graphical abstracts, or publication-ready figure/storyline refinement based on CZH research materials.
---

# CZH Skills

This skill routes CZH-style scientific work for Arabidopsis m6A research: mechanism extraction, academic writing, figure design, methods/protocol structuring, and Nature-style polish.

The source basis is the CZH doctoral midterm report on m6A-mediated transcriptional and post-transcriptional regulation in Arabidopsis, combined with the static/dynamic organization pattern used by Nature Skills.

## Routing Protocol

Follow these steps every time the skill is invoked.

### 1. Load The Manifest And Core Layer

Read `manifest.yaml`.

Always read every file listed under `always_load`. These files define the CZH stance, research scope, output rules, and workflow shared by all tasks.

### 2. Detect The Task Axis

Use the manifest to select one or more task fragments:

- `writing`: abstracts, introductions, thesis sections, manuscript argument, Chinese-to-English academic prose, Nature-style polishing.
- `figure`: scientific drawings, mechanism schematics, graphical abstracts, multi-panel figures, slide figures.
- `mechanism`: claim-evidence mapping, pathway logic, molecular model extraction, discussion framing.
- `protocol`: experimental methods, workflows, reagent/procedure cleanup, method diagrams.
- `review`: pre-submission audit, thesis/report critique, figure/storyline risk check.

If the request is ambiguous, choose the smallest task set that can answer it. Ask only when missing information changes the output form or scientific meaning.

### 3. Load Matching Fragments

Read only the selected task fragment(s) under `static/fragments/task/`. Do not load all fragments by default.

Then read on-demand references only when their condition in `manifest.yaml` is met.

### 4. Work From CZH Scientific Logic

Preserve the research model unless the user explicitly asks for speculative expansion:

1. m6A is written on relevant Arabidopsis RNAs by methyltransferase machinery.
2. Nuclear readers CPSF30-L and ECT12 connect m6A-marked RNAs with heterochromatin maintenance and transcript export.
3. Cytoplasmic reader ECT8 links salt stress to m6A-dependent RNA decay through processing-body components.
4. The research story should move from epitranscriptomic mapping to reader recognition, molecular interaction, chromatin/RNA fate effect, and phenotype.

### 5. Deliver With Audit

Before final delivery, check:

- claim and evidence are aligned;
- plant and m6A terminology are consistent;
- mechanism arrows represent real causal logic;
- figure labels, gene/protein names, and histone marks are accurate;
- English polishing improves clarity without inventing results;
- Chinese academic text keeps scientific precision and avoids empty template prose.

## Output Modes

Default to the user's requested format. If none is specified:

- writing tasks: concise Chinese explanation plus polished English or Chinese draft;
- figure tasks: panel plan plus editable figure instructions or artifact;
- mechanism tasks: claim-evidence-mechanism table plus narrative model;
- protocol tasks: stepwise method with critical controls and purpose;
- review tasks: findings first, then revision priorities.
