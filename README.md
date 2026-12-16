# Academic Paper Workflow Skills

A reusable, source-grounded Agent Skills collection for rigorous academic paper reading and literature presentations. The first stage can be used independently for comprehensive paper understanding and evidence analysis; the remaining Skills support figure verification, presentation planning, HTML production, quality assurance, and editable SVG/PowerPoint compatibility.

## Skill catalog

| Stage | Skill | What it does | Path |
|---|---|---|---|
| 1 | **Paper Reading & Evidence Analysis** | Produces a comprehensive 20-section paper-reading report with traceable bibliographic metadata, research questions, hypotheses, design, data, methods, results, critical evaluation, figure/table inventory, and representative references. | [SKILL.md](skills/paper-evidence-analysis/SKILL.md) |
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

### For standalone paper reading

1. Upload the paper PDF and its supplement, if any.
2. Optionally provide a research topic, review scope, or questions to prioritize.
3. Load **paper-evidence-analysis**.
4. Request the 20-section report. Important claims, numbers, figures, tables, and references should be traceable to the supplied source.
5. Review the critical evaluation and proposed research directions separately from the authors' conclusions.

See [examples/standalone-paper-reading-request.md](examples/standalone-paper-reading-request.md).

### For a new paper presentation

1. Upload the paper PDF and its supplement, if any.
2. Upload the PPTX template if template-specific styling is required.
3. Tell your agent to load the relevant Skills from this repository.
4. Start with **paper-evidence-analysis** and **literature-presentation-storyboard**.
5. Review and approve the written execution plan.
6. Generate HTML, audit it, then create SVG only when requested.

See [examples/new-literature-presentation-request.md](examples/new-literature-presentation-request.md).

### Manual loading

If the agent cannot install GitHub Skills directly, download the repository ZIP and provide the relevant SKILL.md file(s) to the agent. A compatible agent should load only the Skills relevant to the current stage.

## Quality principles

- **Evidence first:** paper facts must be traceable to the supplied PDF or supplement.
- **No fabricated science:** never invent metrics, model configurations, datasets, figures, DOI values, publication metadata, or author conclusions.
- **Explicit uncertainty:** distinguish not reported, not applicable, ambiguous, and not verified.
- **Original visuals:** use only original paper figures or verified extracts; preserve axes, legends, labels, units, and experimental conditions.
- **Clear attribution:** distinguish author conclusions from reported results, reader interpretation, and proposed future work.
- **Template fidelity:** use the user's actual PPTX template as the visual authority; do not invent template page mappings.
- **Progressive disclosure:** each Skill has a focused scope and can be loaded independently.
- **Honest QA:** report pass, fail, not tested, and blocked separately. Never claim a PowerPoint or browser test that was not performed.

## Compatibility and limitations

- Skills are portable instruction packages, not standalone applications. The agent must have a compatible Skills loader and suitable file/PDF/browser/PowerPoint tools for the requested operation.
- Bibliographic fields such as volume, issue, page range, or DOI may be absent or not applicable, especially for preprints and some conference publications. The Skill must mark these fields honestly rather than infer them.
- Complete figure/table indexing requires access to the full paper and, when relevant, its supplement.
- PowerPoint insertion-state and “Convert to Shape” validation requires real Microsoft PowerPoint. Browser or SVG-renderer previews are not substitutes.
- HTML offline operation must be verified; it is not guaranteed merely because the file has an .html extension.
- **License:** This repository is licensed under the [MIT License](LICENSE). Third-party materials, if any, remain subject to their respective licenses and terms.

## Repository structure

- README.md
- examples/
  - new-literature-presentation-request.md
  - standalone-paper-reading-request.md
- evals/
  - README.md
- skills/
  - paper-evidence-analysis/SKILL.md
  - academic-figure-audit/SKILL.md
  - literature-presentation-storyboard/SKILL.md
  - html-literature-deck/SKILL.md
  - presentation-quality-audit/SKILL.md
  - ppt-template-svg-reconstruction/SKILL.md
