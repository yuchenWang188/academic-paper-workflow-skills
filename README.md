# PPT-skills

A reusable, source-grounded Agent Skills collection for academic literature presentations. The repository separates research evidence, figure handling, narrative planning, HTML production, quality assurance, and editable SVG/PowerPoint compatibility into focused Skills.

## Skill catalog

| Stage | Skill | What it does | Path |
|---|---|---|---|
| 1 | **Paper Evidence Analysis** | Extracts a traceable research brief: problem, contributions, method, dataset, configurations, results, limitations, and source locations. | [SKILL.md](skills/paper-evidence-analysis/SKILL.md) |
| 2 | **Academic Figure Audit** | Locates and extracts original paper figures, verifies tables, and creates an asset provenance manifest. | [SKILL.md](skills/academic-figure-audit/SKILL.md) |
| 3 | **Literature Presentation Storyboard** | Turns paper evidence into a logical slide-by-slide execution plan with source figures, template mapping, transitions, and speaker notes. | [SKILL.md](skills/literature-presentation-storyboard/SKILL.md) |
| 4 | **HTML Literature Deck** | Builds an offline-capable 16:9 HTML deck from an approved storyboard, with embedded assets, notes, and navigation. | [SKILL.md](skills/html-literature-deck/SKILL.md) |
| 5 | **Presentation Quality Audit** | Audits and minimally repairs the HTML deck for factual accuracy, layout, interactions, assets, and responsiveness. | [SKILL.md](skills/presentation-quality-audit/SKILL.md) |
| 6 | **PPT Template Reconstruction & Structured SVG** | Rebuilds approved slides using the supplied PPTX template, creates editable SVG, and validates PowerPoint insertion/conversion behavior. | [SKILL.md](skills/ppt-template-svg-reconstruction/SKILL.md) |

## Recommended end-to-end workflow

```text
Paper PDF + Supplement
        |
        v
[1] paper-evidence-analysis
        |
        +------> [2] academic-figure-audit
        |                 |
        v                 v
[3] literature-presentation-storyboard
        |
        |  User approves the written execution plan
        v
[4] html-literature-deck
        |
        v
[5] presentation-quality-audit
        |
        |  User confirms the HTML deck
        v
[6] ppt-template-svg-reconstruction
        |
        v
Editable SVG package + PowerPoint compatibility report
```

The stages are modular. A user can invoke an individual Skill directly; the complete chain is recommended for a new paper presentation. Do not skip user approval gates when the user requests them, and do not advance to a later output format without authorization.

## Quick start

### For a new paper presentation

1. Upload the paper PDF and its supplement, if any.
2. Upload the PPTX template if template-specific styling is required.
3. Tell your agent to load the relevant Skills from this repository.
4. Start with `paper-evidence-analysis` and `literature-presentation-storyboard`.
5. Review and approve the written execution plan.
6. Generate HTML, audit it, then create SVG only when requested.

### Prompt example

See [examples/new-literature-presentation-request.md](examples/new-literature-presentation-request.md).

### Manual loading

If the agent cannot install GitHub Skills directly, download the repository ZIP and provide the relevant `SKILL.md` file(s) to the agent. A compatible agent should load only the Skills relevant to the current stage.

## Quality principles

- **Evidence first:** paper facts must be traceable to the supplied PDF or supplement.
- **No fabricated science:** never invent metrics, model configurations, datasets, figures, DOI values, or author conclusions.
- **Original visuals:** use only original paper figures or verified extracts; preserve axes, legends, labels, units, and experimental conditions.
- **Clear attribution:** distinguish author conclusions from presenter interpretation and suggestions.
- **Template fidelity:** use the user's actual PPTX template as the visual authority; do not invent template page mappings.
- **Progressive disclosure:** each Skill has a focused scope and can be loaded independently.
- **Honest QA:** report pass, fail, not tested, and blocked separately. Never claim a PowerPoint or browser test that was not performed.

## Compatibility and limitations

- Skills are portable instruction packages, not standalone applications. The agent must have a compatible Skills loader and suitable file/PDF/browser/PowerPoint tools for the requested operation.
- PowerPoint insertion-state and “Convert to Shape” validation requires real Microsoft PowerPoint. Browser or SVG-renderer previews are not substitutes.
- HTML offline operation must be verified; it is not guaranteed merely because the file has an .html extension.
- No repository-wide license has been selected. Check the repository owner's terms before redistributing or incorporating the Skills into another product.

## Repository structure

```text
PPT-skills/
├── README.md
├── examples/
│   └── new-literature-presentation-request.md
├── evals/
│   └── README.md
└── skills/
    ├── paper-evidence-analysis/
    │   └── SKILL.md
    ├── academic-figure-audit/
    │   └── SKILL.md
    ├── literature-presentation-storyboard/
    │   └── SKILL.md
    ├── html-literature-deck/
    │   └── SKILL.md
    ├── presentation-quality-audit/
    │   └── SKILL.md
    └── ppt-template-svg-reconstruction/
        └── SKILL.md
```
