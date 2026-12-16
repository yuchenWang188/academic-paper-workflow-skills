---
name: presentation-quality-audit
description: Audit and minimally repair an existing academic HTML slide deck against its approved storyboard, source paper, and supplied PPTX template. Check factual accuracy, figure integrity, typography, overflow, overlap, navigation, speaker notes, citations, and responsive rendering. Use when reviewing, debugging, or revising a literature presentation.
metadata:
  author: yuchenWang188
  version: "1.0.0"
---

# Presentation Quality Audit

## Purpose and boundaries

Perform an evidence-based quality audit of an existing academic HTML presentation and, when requested, make minimal corrections without redesigning it.

This Skill focuses on HTML deck correctness and presentation usability. Use \`ppt-template-svg-reconstruction\` for SVG object construction and PowerPoint insertion/conversion validation.

## Required inputs

Use as available:
1. Current HTML deck.
2. Approved slide execution plan.
3. Original paper PDF and/or evidence ledger.
4. Original PPTX template.
5. User's specific defect list or acceptance criteria.

If the source paper or approved plan is missing, perform only the checks that can be supported and clearly label content verification as incomplete.

## Audit principles

- Audit every slide, not only the cover or selected examples.
- Treat the approved plan as the authority for page order and content; treat the paper as the authority for scientific facts.
- Treat the supplied PPTX as the authority for template styling.
- Do not redesign or rewrite approved content to make the layout easier.
- Prefer concise edits, layout adjustments, and source-faithful table simplification over shrinking all text.
- Never claim a render, browser, or interaction test that was not actually performed.
- Separate **pass**, **fail**, **not tested**, and **blocked**.

## Procedure

### 1. Inventory and baseline

Record:
- HTML filename and version/date if known.
- Number of slides found and expected slide count.
- Slide dimensions/aspect ratio.
- Assets referenced and whether each is embedded or external.
- Navigation, notes, progress, fullscreen, and footer features present.
- Source plan and paper files available for comparison.

### 2. Content fidelity audit

For each slide, verify:
- Title, order, and takeaway match the approved plan.
- Scientific claims are supported by the paper.
- Numbers, units, model names, dataset splits, experimental settings, and metric direction match the source.
- Figure/table numbering, captions, and page references are correct.
- Tables have not lost rows, columns, units, footnotes, or qualifiers.
- Author conclusions are not merged with presenter interpretation.
- DOI and paper title are accurate when available.

Record each issue with the exact slide and source location. Do not silently resolve contradictory paper values; mark them for user review.

### 3. Visual and layout audit

Inspect every slide at:
- 1920×1080.
- 1366×768.

When browser automation or screenshot tools are available:
- Render every slide at both viewport sizes.
- Inspect the actual rendered screenshots, not just the HTML source.
- Check title/body/footer/figure/table bounding boxes.
- Check right and bottom edges, line wrapping, font substitution, clipping, overlap, cross-column collision, and content outside the slide.
- Check figure readability, aspect ratio, labels, axes, legends, and caption placement.
- Check that no slide is dominated by unexplained empty space or overloaded with content.
- Compare the visual hierarchy and colors against the supplied PPTX template.

When rendering tools are unavailable, perform source-level inspection only and mark visual checks “not tested”; do not claim the deck is visually clean.

### 4. Interaction and portability audit

Test, when executable:
- Previous/next buttons.
- Keyboard navigation.
- Slide counter and progress indicator.
- Fullscreen entry/exit.
- Speaker-notes open/close on multiple slides.
- No keyboard conflict while typing in controls.
- All images load.
- No broken relative paths or external network dependencies.
- No uncaught browser-console errors.

For offline claims, test with network disabled or verify that all required assets and fonts are local/embedded.

### 5. Minimal repair loop

If the user asked for correction:
1. Prioritize defects by severity: critical (wrong data, missing slide, broken file), high (overlap, clipped figure, broken navigation), medium (unreadable text, inconsistent template styling), low (minor spacing).
2. Fix the source HTML/CSS/JS, not only a temporary screenshot.
3. Preserve approved content, original figures, slide order, and template elements.
4. Re-render affected slides at both target viewports.
5. Re-run the full deck checks for regressions.

If a fix requires changing the approved narrative or removing scientific content, ask before making that change.

## Required report

Provide a table with:
- Slide number.
- Check category.
- Finding and exact location.
- Severity.
- Status (pass/fail/not tested/blocked).
- Repair made, if any.
- Retest result.

Also report:
- Slide count and 16:9 status.
- Viewports actually tested.
- Asset loading and offline status.
- Interaction tests actually executed.
- Remaining risks and user actions required.

Do not summarize an untested checklist as “all passed”.

## Example trigger

“请全面检查这份 HTML 文献汇报，逐页核对论文数据和原图，在 1920×1080、1366×768 下检查溢出、重叠、字体、备注和翻页功能。发现问题后直接最小化修复，并给出逐页检查结果。”
