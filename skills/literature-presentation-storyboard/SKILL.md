---
name: literature-presentation-storyboard
description: Turn a source-grounded research paper into a logical, slide-by-slide academic presentation plan with key claims, original figures, data, transitions, speaker notes, timing, and template mapping. Use when planning a journal-club, lab meeting, thesis, or conference-paper presentation before slide production.
metadata:
  author: yuchenWang188
  version: "1.0.0"
---

# Literature Presentation Storyboard

## Purpose and boundaries

Design the intellectual narrative and slide plan for an academic paper presentation. The output is a detailed execution brief, not a finished slide deck.

Use this Skill after \`paper-evidence-analysis\` when an evidence brief exists. If no evidence brief exists, analyze the supplied paper first or invoke that Skill. Use \`academic-figure-audit\` to locate/extract original visuals.

## Inputs

Use:
- The supplied paper PDF and/or its evidence brief.
- The supplied PPTX template, if the user wants template-specific page mapping.
- Audience, talk duration, target slide count, language, and emphasis, if provided.
- User-approved constraints and previously confirmed decisions in the current task.

If an essential detail is missing, choose a reasonable default and state it. Ask one direct question only when the missing detail would materially change the plan.

## Planning principles

- Build one coherent research story, not a sequence of disconnected paper sections.
- Do not mechanically allocate one slide to every category or paper section.
- Choose slide count based on evidence volume, audience familiarity, and speaking time.
- Each slide must have one primary takeaway. Combine related material when that improves the narrative.
- Use original figures/tables only when they carry evidence that matters to the story.
- Preserve exact paper terminology, numbers, metric direction, experimental conditions, and caveats.
- Do not invent missing methods, datasets, results, author claims, or DOI information.
- Separate **论文已有结论** from **汇报者解读/建议** on every slide where both appear.
- If a PPTX template is supplied, inspect its actual pages and map each slide to a specific template page. Never invent a template page number or visual element.
- Keep the main presentation focused; move dense derivations, extended tables, and secondary details to speaker notes or appendix suggestions only when appropriate.

## Procedure

### 1. Establish the talk brief

Record:
- Audience and assumed background.
- Talk duration.
- Target slide count or the basis for choosing it.
- Language.
- Required emphasis and exclusions.
- Requested output stage (execution plan only, HTML, SVG, or PPTX).

Do not silently advance to a later production stage.

### 2. Define the narrative arc

Choose a paper-appropriate sequence. A common pattern is:
1. Why the problem matters.
2. What exact gap or failure remains.
3. What the paper contributes.
4. How the method works.
5. What data and evaluation protocol support the claims.
6. What the main results show.
7. What ablations or analyses establish.
8. What the paper does not establish.
9. What the audience should remember.

Reorder or combine these elements when the paper's actual logic requires it.

### 3. Select slide evidence

For each proposed slide:
- State the main question the slide answers.
- Choose the smallest set of claims needed to answer it.
- Attach each factual claim to a source location from the evidence brief or PDF.
- Select the original figure/table that best supports the takeaway.
- Include key values only with metric direction and experimental conditions.
- Mark missing evidence “待核对” and explain what source is missing.

Do not put an entire paper table on a slide if a clearly labeled, faithful excerpt is more readable. If only selected rows are shown, label it “原表重点行摘录” and preserve the original table number.

### 4. Map to the supplied template

When a PPTX is provided:
- Inspect its slide layouts, page dimensions, title areas, footer/header elements, palette, typography, margins, and reusable content arrangements.
- For every planned slide, record the exact template reference page and which elements are reused.
- Distinguish template reference from the paper's original figure/table source.
- If no template page is suitable or the template cannot be inspected, mark the mapping “待核对”; do not fabricate a match.

When no template is provided, describe a restrained layout recommendation without claiming it comes from a template.

### 5. Write slide-by-slide execution details

Every slide entry must contain:

1. Slide number and title.
2. One-sentence core takeaway.
3. The audience question answered.
4. Detailed on-slide scientific text (concise, ready to place).
5. What belongs in speaker notes rather than on the slide.
6. Original paper figure/table: number, caption, PDF viewer page, printed page if known, and required labels/conditions to preserve.
7. Key numerical values and their source locations.
8. Exact template reference page and reused layout elements, or “待核对”.
9. **论文已有结论**.
10. **汇报者解读/建议**, clearly labeled and phrased cautiously.
11. Transition from the previous slide and setup for the next slide.
12. Suggested speaking time.

### 6. Check the complete sequence

Review:
- Is the research question clear before the method appears?
- Are contributions linked to the problem they solve?
- Are dataset, training protocol, baselines, and metrics sufficiently explained before results?
- Are different experiments separated when their conditions differ?
- Does every result slide explain what the metric means and whether higher/lower is better?
- Are limitations and unsupported claims handled fairly?
- Does the final slide distinguish author conclusions from presenter suggestions?
- Does the total speaking time fit the requested duration?

## Required output

Return:
1. Talk brief and assumptions.
2. Page count and narrative arc.
3. A slide-by-slide execution plan with all 12 required fields above.
4. A separate figure/table usage list.
5. A list of unresolved evidence and template-mapping questions.
6. A final logic and timing check.

If the user says “本轮只交付执行稿”, stop after the written plan and wait for confirmation.

## Example trigger

“请根据这篇论文和我的 PPT 模板，先设计一份 12–14 页的组会汇报执行稿。每页标明论文原图、关键数据、模板参考页、讲稿备注和前后逻辑。本轮不要生成页面文件。”
