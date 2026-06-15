# CZH Skills

`czh-skills` is a Codex Skill set for CZH-style Arabidopsis m6A research work, built in the same router-plus-references spirit as Nature Skills.

It supports:

- CZH写作 / Nature-style academic writing
- CZH绘图 / mechanism schematics and graphical abstracts
- Arabidopsis m6A mechanism extraction
- thesis/report polishing
- methods and protocol cleanup
- pre-submission review and figure/storyline audit

## Install

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R czh-skills ~/.codex/skills/
```

Then invoke it in Codex:

```text
Use $czh-skills to polish this Arabidopsis m6A abstract in Nature style.
```

```text
Use $czh-skills to draw a mechanism schematic for the CPSF30-L/ECT12 heterochromatin model.
```

## Structure

```text
czh-skills/
├── SKILL.md
├── manifest.yaml
├── agents/
│   └── openai.yaml
├── static/
│   ├── core/
│   │   ├── stance.md
│   │   └── workflow.md
│   └── fragments/
│       └── task/
│           ├── figure.md
│           ├── mechanism.md
│           ├── protocol.md
│           ├── review.md
│           └── writing.md
└── references/
    ├── czh-figure-style.md
    ├── czh-methods-map.md
    ├── czh-research-map.md
    └── czh-writing-style.md
```

## Source Basis

The skill is distilled from `CZH 2.docx`, a doctoral midterm report on m6A-mediated transcriptional and post-transcriptional regulation in Arabidopsis, including CPSF30-L, ECT12, ECT8, caRNA m6A-seq, heterochromatin maintenance, transcript nuclear export, RNA decay, and salt stress response.

## License

Add a license before public release if you want others to reuse or modify the skill.
