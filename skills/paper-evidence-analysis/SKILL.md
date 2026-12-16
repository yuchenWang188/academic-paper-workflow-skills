---
name: paper-evidence-analysis
description: Extract a traceable, source-grounded research brief from a supplied paper PDF or Markdown, including research questions, contributions, methods, datasets, configurations, results, limitations, and figure/table evidence. Use when preparing a literature review, journal-club talk, paper presentation, or evidence-based research summary.
metadata:
  author: yuchenWang188
  version: "1.0.0"
---

# Paper Evidence Analysis

## Purpose and boundaries

Turn a supplied research paper into a verifiable evidence base that can support a literature presentation, paper discussion, or research note.

This Skill analyzes the paper; it does not design slides, extract image files, or create HTML/PPTX. Hand off to:
- \`literature-presentation-storyboard\` for slide planning.
- \`academic-figure-audit\` for original figure/table extraction and asset verification.
- \`html-literature-deck\` only after the user approves a storyboard and asks for HTML.

## Inputs

Use, in this order:
1. The paper PDF supplied in the current task.
2. Paper Markdown or extracted text supplied by the user.
3. Supplementary material supplied by the user.
4. User notes or AI explanations as secondary aids, never as replacements for the paper.

Ask one focused question only if the target paper or its main file is ambiguous. If a requested section or supplement is missing, mark it as unavailable rather than searching for a substitute.

## Evidence rules

- Treat the supplied paper and its supplied supplements as the factual authority.
- Do not browse for other papers, external images, or outside explanations unless the user explicitly requests external research.
- Preserve the paper's terminology, model names, dataset names, metric names, units, conditions, and metric direction.
- Never silently repair, reconcile, or average conflicting values. Record each value with its source location and mark the discrepancy for verification.
- Distinguish these evidence classes:
  - **Paper-stated:** explicitly stated by the authors.
  - **Reported result:** a value or finding shown in a table, figure, or experiment description.
  - **Derived calculation:** arithmetic computed from reported values; show the formula and inputs.
  - **Presenter interpretation:** a cautious explanation not claimed by the paper.
  - **Not reported:** information absent from the supplied sources.
- Cite important claims with the PDF viewer page and, when visible, the paper's printed page, section, figure/table/equation number.
- Use short quotations only when exact wording is essential. Prefer accurate paraphrase plus a precise source location.
- If OCR or parsed text is garbled, inspect the exact PDF page image when tools permit. Do not guess from a partial extraction.

## Procedure

### 1. Inventory the sources

Record:
- Exact paper title and authors as printed.
- Venue, publication status, year/date, DOI or other identifier only if present in the supplied paper.
- Main PDF page count and whether supplementary material is present.
- Any known gap: missing appendix, missing pages, unreadable scans, or incomplete Markdown.

Keep PDF viewer page numbers distinct from printed page numbers.

### 2. Read the paper by evidence-bearing sections

Inspect the sections needed to support the user's requested scope:
- Abstract and introduction: motivation, problem, research question, claimed contributions.
- Related work: only the paper's own positioning and stated comparison.
- Method: components, inputs/outputs, equations, assumptions, model roles, training/inference flow.
- Dataset: source, scale, labels, splits, filters, scenario categories, collection protocol.
- Experimental setup: models, baselines, training/fine-tuning/frozen status, hyperparameters, hardware, compute, evaluation protocol.
- Results: main tables/figures, comparisons, metric direction, conditions, uncertainty or statistical tests if reported.
- Ablations and analysis: what is removed or changed, and what the authors conclude.
- Limitations, discussion, and conclusion: preserve the authors' explicit wording and scope.
- Supplement: consult only where necessary to verify requested settings, additional results, or implementation details.

Do not claim to have read the full paper if only selected sections were inspected.

### 3. Build a claim-to-source evidence ledger

For every key claim, record:
- Claim ID.
- Claim in concise language.
- Evidence class.
- Exact source location.
- Supporting figure/table/equation if applicable.
- Conditions and caveats.
- Confidence: direct, partial, ambiguous, or unavailable.

A claim without a source location must not be presented as a paper fact.

### 4. Verify names, configurations, and numerical results

Create separate inventories for:
- Model names and their roles.
- Dataset names, subsets, splits, counts, and units.
- Training states: pretrained, frozen, fine-tuned, LoRA-tuned, or inference-only.
- Baselines and comparison conditions.
- Metrics, units, direction (higher/lower is better), and aggregation method.
- Hardware, batch size, resolution, training duration, and compute cost when reported.

Cross-check every number used in the final summary against its original table, figure, caption, or paragraph. Preserve significant digits and qualifiers such as approximately, at least, over, or up to.

### 5. Inventory visual evidence

List every relevant figure and table with:
- Figure/table number and caption.
- PDF viewer page and printed page if available.
- What it supports.
- Required labels, axes, legends, units, and experimental conditions.
- Whether the original visual is available and readable.

Do not redraw or substitute a paper figure in this Skill.

### 6. Separate conclusions from interpretation

Summarize:
- What the authors explicitly conclude.
- What the results support but the authors do not explicitly claim.
- What remains uncertain or untested.
- Possible presenter questions or follow-up experiments, clearly labeled as suggestions.

Do not describe a possible future direction as an established result.

## Required output

Unless the user requests another format, produce a Markdown research brief with:

1. **Paper identity and source coverage**
2. **Problem and research question**
3. **Main contributions**, each paired with the problem it addresses and its evidence location
4. **Method overview**, including component roles and data flow
5. **Dataset and experimental protocol**
6. **Key results**, with exact values, metric direction, and conditions
7. **Ablations and analysis**
8. **Author-stated limitations and conclusion**
9. **Figure/table inventory**
10. **Claim-to-source evidence ledger**
11. **Unresolved items**, each marked as “待核对” with the missing evidence specified

Use tables for comparisons and compact prose for interpretation. Do not pad the report with generic background.

## Quality gate

Before delivery, verify:
- Every key number is traceable to the supplied source.
- Model and dataset names are exact and not conflated.
- Metric direction and experimental conditions are preserved.
- Author conclusions are separated from presenter interpretation.
- Missing information is explicitly marked.
- No external paper, image, or invented detail has entered the factual summary.

## Example trigger

“请只依据我上传的论文 PDF，整理研究问题、方法、数据集、训练配置、实验结果和局限，并给每项关键结论标注 PDF 页码和图表来源。不要检索其他论文。”
