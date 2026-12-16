---
name: paper-evidence-analysis
description: Use when a user supplies an academic paper and wants rigorous, comprehensive paper reading, understanding, critical evaluation, a literature-review note, or a traceable evidence brief. Covers bibliographic metadata, research questions and hypotheses, design, datasets or samples, methods, analysis workflow, metrics, findings, results, contributions, relevance to the user's research, all figures and tables, critical questions, future ideas, and representative references. Also use as the evidence-analysis stage of an academic literature presentation workflow.
metadata:
  author: yuchenWang188
  version: "1.1.0"
---

# Academic Paper Reading & Evidence Analysis

## Purpose

Turn a supplied academic paper into a rigorous, source-grounded reading report that helps the user understand the paper, evaluate its evidence, connect it to a research direction, and retrieve important figures, tables, and references later.

This Skill can be used independently for paper reading, literature review, research discussion, and critical analysis. It is also the first evidence stage in the repository's literature-presentation workflow.

## Scope and handoffs

This Skill analyzes and explains the paper. It does not create slides, extract image files, or generate HTML/PPTX.

When the user wants a presentation:
- Use **academic-figure-audit** to locate, extract, and verify original figures and tables.
- Use **literature-presentation-storyboard** to plan the presentation after the evidence report is ready.
- Use **html-literature-deck** only when the user requests HTML and the required plan/approval gate has been satisfied.
- Use **presentation-quality-audit** to inspect the resulting HTML.
- Use **ppt-template-svg-reconstruction** only when the user explicitly requests the template-based SVG/PowerPoint stage.

Do not automatically advance to another stage.

## Inputs and source priority

Use sources in this order:

1. The paper PDF supplied in the current task.
2. Paper Markdown or extracted text supplied by the user.
3. Supplementary material supplied by the user.
4. User notes or AI explanations as navigation aids only; verify factual claims against the paper.

Use the research topic, review scope, and comparison criteria explicitly supplied in the current request. If these are absent, use only clearly relevant, current, user-confirmed context. Respect the latest correction or exclusion; do not revive abandoned topics or silently assume that an old research direction is still active. If the connection cannot be established reliably, state the uncertainty or ask one focused question.

Do not browse for external papers, bibliographic records, explanations, figures, or datasets unless the user explicitly authorizes external research or metadata verification. If authorized, prioritize publisher pages, official proceedings, DOI registries, and dataset/project documentation. Keep externally verified metadata separate from information printed in the supplied paper and cite the external source and access date.

Ask one focused question only when the target paper, source file, or a necessary research-comparison target is ambiguous. Otherwise proceed and mark unavailable information explicitly.

## Evidence and integrity rules

- Treat the supplied paper and its supplied supplements as the factual authority.
- Never invent authors, publication year, venue, volume, issue, page range, DOI, hypothesis, dataset size, model configuration, metric, statistical significance, figure/table caption, or author conclusion.
- For each bibliographic field, distinguish **not reported in the supplied source** from **not applicable**. For example, a conference paper may have no journal volume or issue; an arXiv preprint may have no journal page range.
- Distinguish these evidence classes:
  - **Author-stated:** explicitly stated by the authors.
  - **Reported result:** shown in an experiment description, figure, table, or appendix.
  - **Derived calculation:** calculated from reported values; show the formula and inputs.
  - **Reader assessment:** critical interpretation made during this analysis.
  - **Proposed direction:** a new idea suggested for future work, not a paper result.
  - **Not reported / not applicable:** absent or irrelevant to this paper.
- Separate formal hypotheses explicitly stated by the authors from assumptions, intuitions, or hypotheses reconstructed by the reader. Never attribute a reconstructed hypothesis to the authors.
- Cite important claims with the PDF viewer page and, when visible, the paper's printed page, section, figure/table/equation number. Keep viewer page numbers distinct from printed page numbers.
- If the source is Markdown without reliable PDF pagination, cite section headings and figure/table numbers. Do not fabricate page numbers.
- If OCR or parsed text is garbled, inspect the exact PDF page image when tools permit. Do not guess from partial extraction.
- Preserve the paper's terminology, model names, dataset names, units, metric names, metric direction, experimental conditions, and significant digits.
- Never silently reconcile conflicting values. Report each value with its source location and explain the discrepancy.
- Do not claim statistical significance unless the paper reports an appropriate test or statistical evidence.
- Distinguish the authors' explicit limitations from additional limitations identified by the reader.
- Do not claim to have read the full paper if only selected sections or pages were inspected.

## Procedure

### 1. Inventory the source material

Record:
- Exact paper title and authors as printed.
- Source files, page count, publication information visible in the supplied source, and whether supplementary material is present.
- Missing pages, unreadable scans, incomplete Markdown, missing appendices, or unavailable figures/tables.
- The user's requested scope, language, length, and research/review direction.

### 2. Map the paper's argument

Read the abstract, introduction, related work, method, experimental setup, results, discussion, limitations, conclusion, references, and relevant supplementary sections.

Build a concise argument chain:

Problem → gap or bottleneck → research question → hypothesis or design rationale → method → evidence → findings → conclusion.

Do not force an experimental structure onto theoretical, survey, position, dataset, benchmark, or system-design papers.

### 3. Extract the 20 requested dimensions

Use the exact 20-section output structure below. Adapt sections that genuinely do not apply, but retain their headings and explain why they are not applicable.

### 4. Build a claim-to-source evidence ledger

For important claims, record:
- Claim ID.
- Claim in concise language.
- Evidence class.
- Exact source location.
- Supporting figure, table, equation, or appendix.
- Conditions, assumptions, and caveats.
- Confidence: direct, partial, ambiguous, or unavailable.

A claim without a source location must not be presented as an established paper fact.

### 5. Verify methods and numerical results

Create inventories for:
- Research assumptions, threat model, attacker capabilities, and security guarantees when relevant.
- Algorithms, models, components, inputs/outputs, and training or inference roles.
- Datasets, subsets, splits, sample counts, labels, and units.
- Baselines and comparison conditions.
- Metrics, definitions, direction (higher/lower is better), aggregation, and statistical tests.
- Software, libraries, tools, platform versions, hardware, configurations, and compute budgets when reported.

Cross-check every important number against its original table, figure, caption, or paragraph. Preserve qualifiers such as approximately, at least, over, and up to.

### 6. Inventory every figure and table

List all figures and tables in the main paper. Include supplementary figures and tables in a separate subsection when supplementary material is supplied. Do not list only the figures selected as most important.

For each item, record its number, exact title/caption (or clearly labeled shortened title), PDF viewer page, printed page if available, core content, and the claim/evidence it supports.

### 7. Critically evaluate the work

Evaluate the clarity of the research question, adequacy of the design, data/sample validity, baseline fairness, reproducibility, statistical support, robustness, external validity, and whether the conclusions stay within the evidence.

Separate:
- Confirmed methodological or reporting problems.
- Questions that cannot be resolved from the supplied paper.
- Reader interpretations that require further evidence.

### 8. Connect the paper to the user's research

Explain the connection to the research topic or review direction the user has stated or confirmed. Identify which concepts, methods, datasets, metrics, baselines, or open problems are reusable. Do not force a connection when the paper is only tangentially related.

## Required output: 20-section reading report

Unless the user requests another format, write in Chinese and use the following 20 numbered sections. Keep the numbering and section order. Use compact tables for metadata, comparisons, figures/tables, and references.

### 1. 文献信息

Include:
- 作者
- 发表年份
- 论文标题
- 期刊或会议名称
- 卷号
- 期号
- 起止页码
- DOI
- 发表状态（同行评审、已接收、预印本、技术报告或无法确认）
- 信息来源位置

For each missing field, write **文中未提供** or **待核对**. Use **不适用** only when the field does not apply. Do not infer a DOI or publication metadata from a title alone.

### 2. 核心科学问题或技术瓶颈

Explain what problem the paper addresses, why it matters, what existing approaches cannot adequately solve, and the precise gap the work targets. Avoid generic background that does not lead to the research question.

### 3. 核心研究假设或理论构想

List the authors' explicit hypotheses or theoretical propositions. If no formal hypothesis is stated, say so and summarize the authors' design rationale separately. Label any reader-reconstructed hypothesis as **读者归纳，非作者原文假设**.

### 4. 研究设计

Classify and explain the overall design, such as theoretical analysis, formal proof, simulation, controlled experiment, benchmark evaluation, system implementation, case study, survey, observational study, or mixed methods. Explain why the design is suitable for the research question and identify its major assumptions.

### 5. 数据 / 样本来源

Describe data or sample origins, acquisition/collection method, scale, selection and exclusion criteria, labels, splits, sample characteristics, and data availability. For system/security papers, include traffic, logs, attack traces, test cases, workloads, or testbed details. For a paper without empirical data, state **不适用** and explain the basis of the theoretical or design analysis.

### 6. 方法与技术

Explain the key algorithms, models, architectures, mathematical methods, threat models, protocols, experimental platforms, software/tools, versions, materials, configurations, and parameters. Explain each component's role rather than merely listing names.

### 7. 分析流程

Describe the experiment, simulation, implementation, or theoretical derivation step by step. Make inputs, processing stages, outputs, and dependencies clear. Use a numbered pipeline when helpful.

### 8. 数据分析与评价指标

Describe statistical methods, validation procedures, baselines, metrics, metric definitions and directions, aggregation, confidence intervals, significance tests, robustness checks, ablations, and validity threats. Explicitly state when a method or statistical test is not reported.

### 9. 核心发现

Extract the most important scientific findings or observed mechanisms. Explain what the evidence reveals and how it answers the research question. Separate direct observations from interpretation.

### 10. 主要实验结果

Summarize the most important quantitative and qualitative results. Include exact values, units, baselines, conditions, metric direction, and source locations. Use a compact table when there are multiple experiments. Do not imply statistical significance without evidence.

### 11. 辅助结果

Summarize supporting results such as ablations, sensitivity analysis, robustness, generalization, error analysis, case studies, efficiency, scalability, or additional theoretical results. Explain how they support or qualify the main claims.

### 12. 作者最终结论

State the conclusions the authors themselves draw, their claimed scope, and the evidence they rely on. Do not mix in the reader's recommendations.

### 13. 对所属领域的具体贡献

Identify the paper's contribution to the relevant field in terms of theory, technology, method, evaluation, dataset, system, or application. Explain what is new relative to the gap identified by the paper. Do not call a contribution novel merely because the authors claim it; qualify the assessment based on the supplied evidence.

### 14. 与用户研究主题或综述方向的关联

Use the user's current, explicitly stated research topic first. If it is not stated in the current request, use only reliable and current user-confirmed context. Explain:
- Direct conceptual overlap.
- Reusable methods, models, datasets, metrics, or evaluation protocols.
- Differences in problem assumptions and scope.
- What can and cannot be transferred to the user's work.
- Whether the paper is central, supporting, background, or only tangential to the review.

If the research direction is unclear, say so rather than guessing.

### 15. 综述中值得重点讨论的亮点

Identify the paper's potentially important points for a literature review, including:
- Foundational or representative value.
- Distinctive assumptions or design choices.
- Controversial claims or competing interpretations.
- Strengths and author-stated limitations.
- Unresolved issues and future implications.

Explain why each point deserves discussion; do not simply label the paper as important.

### 16. Figure 与 Table 完整索引

List every figure and table in the main paper, and separately list supplementary figures/tables if available. Use a table with:
- 编号与类型（Figure / Table）
- 标题或图注
- PDF 阅读器页码
- 论文印刷页码
- 核心内容概述
- 支持的结论或证据价值

Preserve the original numbering. If a caption, page, or item is unreadable or absent, mark it as unavailable. Do not invent missing figures or silently omit less relevant ones.

### 17. 对研究严谨性与结论可靠性的评价

Give a reasoned assessment of:
- Research question and logical coherence.
- Design and method suitability.
- Data/sample quality and representativeness.
- Baseline and comparison fairness.
- Reproducibility and implementation transparency.
- Statistical and robustness evidence.
- Whether the conclusion is proportional to the evidence.

Use qualitative judgments such as **较强 / 中等 / 较弱 / 证据不足** only with reasons. Distinguish the paper's demonstrated strengths from the reader's confidence assessment.

### 18. 阅读疑问与潜在不足

List questions or weaknesses identified during reading. Separate **已能由论文证据确认的问题** from **需要作者澄清或补充实验的问题**. Consider missing baselines, unclear definitions, possible data leakage, confounding factors, limited threat models, weak external validity, incomplete statistics, or reproducibility gaps only when relevant.

### 19. 研究启发与未来探索方向

Propose actionable ideas inspired by the paper, such as new hypotheses, experiments, comparisons, ablations, datasets, metrics, system designs, or theoretical extensions. For each idea, briefly explain its motivation and a feasible way to test it. Label these as **本文启发的后续设想**, not as author conclusions.

### 20. 代表性参考文献

Select 2–3 representative references that are actually cited by the paper and are useful for tracing its intellectual background. Give the most complete available format:

作者，年份，标题，期刊 / 会议，卷号(期号)，起止页码，DOI（如有）。

Prefer foundational, method-defining, or directly contrasted works. Do not invent missing bibliographic fields or silently substitute external references. If the paper's reference list omits a field, mark it **原文未提供**; if external metadata verification is authorized, cite the verified record separately.

## Output adaptation

- Preserve all 20 headings even when the paper is theoretical, a survey, a dataset paper, or a system paper. Mark genuinely irrelevant experimental fields as **不适用** with a short explanation.
- If the user requests a strict word/page limit, compress explanations but retain all 20 dimensions and essential evidence locations.
- If the user asks only for selected sections, provide those sections without pretending to have completed the full 20-section report.
- If only part of the paper was inspected, add a source-coverage note at the beginning and identify the uninspected sections.
- Use the user's requested citation style if specified. Otherwise use consistent author-year references and precise paper locations.

## Final quality gate

Before delivery, verify:
- All 20 requested sections are present and in order.
- Bibliographic metadata is source-grounded; missing DOI, volume, issue, or pages are not fabricated.
- Formal author hypotheses are not confused with reader interpretations.
- Data/sample scale, model names, configurations, metrics, and results match the source.
- Metric direction, units, comparison conditions, and qualifiers are preserved.
- All figures and tables are inventoried, with supplementary material separated.
- Important claims have precise source locations.
- Author conclusions, reader evaluation, confirmed weaknesses, open questions, and proposed ideas are clearly separated.
- The 2–3 representative references are present in the paper's own bibliography.
- No external paper, image, dataset, or unsupported detail has entered the factual summary.
- Unreadable, missing, ambiguous, or untested items are explicitly reported.
