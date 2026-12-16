---
name: html-literature-deck
description: Build a complete offline-capable 16:9 HTML slide deck from an approved academic presentation storyboard, preserving original paper figures, source citations, speaker notes, navigation, and the supplied template's visual language. Use when the user explicitly requests HTML presentation pages.
metadata:
  author: yuchenWang188
  version: "1.0.0"
---

# HTML Literature Deck

## Purpose and boundaries

Generate a usable HTML presentation from a user-approved slide execution plan. This Skill owns HTML implementation only.

- Do not generate SVG or PPTX unless the user explicitly requests that stage.
- Do not change the approved story, slide order, claims, figures, or numbers.
- Use \`literature-presentation-storyboard\` if no approved slide plan exists.
- Use \`academic-figure-audit\` if required original paper images are missing or need verification.
- Use \`presentation-quality-audit\` after generation when the user requests a quality check or revision.

## Required inputs

1. User-approved slide execution plan.
2. The supplied paper PDF or source-grounded evidence brief.
3. The supplied PPTX template when the HTML must reproduce its visual style.
4. Original paper figures/tables or verified extracted assets.
5. Requested output location and any interaction requirements.

If the user has not approved the plan, do not assume approval. Ask whether to prepare the plan first unless the user explicitly asks to skip that stage.

## Design and implementation rules

### 1. Preserve the approved design

- Use the template as a visual system, not as a source of content.
- Reuse only actual template elements: layout, title region, footer, colors, typography hierarchy, margins, lines, borders, and shapes.
- Do not invent new decorative elements or substitute a generic theme.
- Inspect the actual PPTX dimensions and sample slides before implementing template-specific styling.
- If a specific template reference page is not established, mark it unresolved rather than guessing.

### 2. Build the presentation canvas

- Use a consistent 16:9 slide coordinate system.
- Each slide should fit the presentation canvas without document scrolling.
- Scale the slide to the available viewport while preserving aspect ratio.
- Keep titles, body text, tables, footnotes, figure labels, and citations legible at projection size.
- Prefer editing content density and layout over shrinking text below a readable size.
- Avoid arbitrary absolute pixel sizes that fail at smaller viewports.

### 3. Use source-faithful visuals

- Use only original paper figures or verified assets derived from the supplied paper.
- Do not generate AI illustrations, recreate method diagrams, or source images from the web.
- Keep each figure intact where possible. Do not crop axes, labels, legends, panel identifiers, units, or experimental conditions.
- If a table is re-rendered in HTML, preserve every value, header, unit, row order, footnote, and metric direction.
- If only selected rows are displayed, label the content as a selected excerpt and retain the original table number.

### 4. Keep the HTML portable

Default to one self-contained HTML file:
- Inline CSS and JavaScript.
- Embed original images as data URIs where file size and runtime permit.
- Do not rely on remote scripts, CDNs, network fonts, or external image URLs.
- Do not require a local server for ordinary viewing unless the implementation genuinely needs one; if it does, provide exact launch instructions.
- Keep browser-console errors and missing assets at zero before delivery.

If a multi-file package is necessary due to asset size, provide a clear folder structure and ensure all paths are relative and portable.

### 5. Interaction requirements

Unless the user requests otherwise, provide:
- Previous/next controls.
- Keyboard navigation (left/right arrows and PageUp/PageDown; Space may advance).
- A slide counter and progress indicator.
- Fullscreen support where the browser allows it.
- A speaker-notes control for each slide.
- A clear way to close notes and return to the slide.

Controls must work; do not include decorative or inert buttons. Do not intercept keyboard input while the user is typing in an editable control.

### 6. Scientific content and attribution

- Preserve every paper claim, number, condition, metric direction, and uncertainty from the approved plan.
- Mark the source of each figure/table and include paper title plus DOI when available in the supplied source.
- If DOI is absent from the supplied paper, mark it unavailable; do not invent one.
- Separate **论文已有结论** and **汇报者建议/讨论** visually and verbally.
- Speaker notes may explain terminology and transitions but must not add unsupported scientific claims.

## Build workflow

1. Read the approved plan and build a slide inventory.
2. Map each slide to its template reference and original source assets.
3. Extract or embed the original assets; verify every image.
4. Implement the slide shell, template styles, content, notes, and navigation.
5. Render all slides at 1920×1080 and 1366×768 when browser tooling is available.
6. Fix overflow, overlap, clipping, unreadable text, broken notes, and navigation defects.
7. Recheck content fidelity against the approved plan and paper evidence.
8. Deliver the complete HTML and exact preview/opening instructions.

## Required handoff

Provide:
- Complete HTML file or a clearly structured portable package.
- Preview/opening instructions.
- Short change summary.
- Per-slide QA status, including any checks that could not be performed.

Do not claim offline compatibility until the HTML has been opened with network access unavailable or its assets have otherwise been verified as fully embedded.

## Example trigger

“执行已确认的文献汇报执行稿，一次性生成全部 16:9 HTML 页面。图片全部使用论文原图，保留备注、键盘翻页、全屏和进度条，HTML 必须可以离线打开。”
