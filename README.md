# PPT Skills

A reusable collection of agent skills for creating and rebuilding presentations from approved content and user-supplied PowerPoint templates.

## Included skills

| Skill | Purpose | Path |
|---|---|---|
| **PPT 模板复刻与结构化 SVG 生成** | Rebuild approved HTML slide decks using the supplied PPTX template, produce editable structured SVG slides, embed original research figures, and validate PowerPoint insertion/conversion behavior with honest evidence reporting. | [SKILL.md](skills/ppt-template-svg-reconstruction/SKILL.md) |

## Quick start

1. Provide the confirmed HTML slide deck.
2. Provide the current PowerPoint template (.pptx).
3. Provide the paper PDF or original figure/data source if the HTML does not already contain the required original figures.
4. Ask your agent to load skills/ppt-template-svg-reconstruction/SKILL.md.
5. State the current output stage: execution plan, HTML, SVG, or PPTX. The Skill never assumes a later stage is authorized.

## Principles

- Preserve the user's approved content, slide order, and supplied template.
- Do not invent paper facts, experimental results, parameters, or figures.
- Use editable native SVG text and one complete embedded image per original figure.
- Measure the current template's actual page dimensions; never reuse dimensions from another project.
- Distinguish browser preflight from Microsoft PowerPoint insertion and shape-conversion tests.
- Report measured, unmeasured, and failed checks separately. Never claim a test that was not performed.

## Source of truth

The canonical Skill is maintained in the user's Notion workspace:
[PPT模板复刻与结构化SVG生成](https://app.notion.com/p/43862c1460f981678e97f5b716d21f28)

This repository contains a portable copy for use by other agents. Update the repository copy when the canonical Notion Skill changes.
