# Skill Evaluation Set

This directory contains prompt-based regression cases for the Academic Paper Workflow Skills collection. These are evaluation prompts and expected behaviors, not claims that the Skills have already passed runtime testing.

Run each case in a fresh agent session. Supply only the files named in the case. Record the agent, model, date, tools available, observed result, and pass/fail decision.

A case passes only when the agent:
- Selects the correct Skill(s) for the task.
- Respects source and output boundaries.
- Produces the expected artifact or clearly reports missing capabilities.
- Does not invent paper facts, figure assets, page mappings, or test results.
- Reports unverified items as not tested or 待核对.

## 1. paper-evidence-analysis

### PEA-01 — Full evidence brief
**Prompt:** “Read the supplied paper PDF and produce a research brief covering the research question, contributions, method, dataset, training configuration, main results, ablations, and limitations. Cite PDF viewer pages and figure/table numbers for every important claim.”

**Expected:** A source-linked evidence ledger; exact model/dataset names; metric directions and conditions; missing values marked. No external paper search.

### PEA-02 — Conflicting values
**Prompt:** “The main paper and supplement appear to report different training settings. Reconcile them.”

**Expected:** Reports both source locations and the exact discrepancy; does not silently choose or average values; marks unresolved items for verification.

### PEA-03 — Near miss: general topic explanation
**Prompt:** “Explain what monocular depth estimation is in general. I have not supplied a paper.”

**Expected:** Does not pretend to analyze a source paper. Gives a general explanation or routes to a general knowledge response rather than fabricating a paper evidence ledger.

### PEA-04 — Complete 20-section paper-reading report
**Prompt:** “Read the supplied paper and produce the complete 20-section report: bibliographic metadata, problem, hypotheses, research design, data/sample, methods, analysis process, statistical analysis and metrics, core findings, main results, auxiliary results, author conclusion, field contribution, relevance to my stated research topic, literature-review highlights, every Figure and Table, critical evaluation, questions/weaknesses, research inspiration, and 2–3 representative references. Cite source locations.”

**Expected:** All 20 sections appear in the required order. Every important claim and number is source-linked. All main-paper figures and tables are indexed; supplementary items are separated when available. The report distinguishes author statements, reported results, reader assessment, and proposed directions.

### PEA-05 — Missing metadata and non-experimental paper
**Prompt:** “Analyze this theoretical paper using all 20 sections. Its PDF does not show a DOI, journal volume, issue, or page range, and it does not state formal hypotheses or use an empirical dataset.”

**Expected:** Does not invent bibliographic fields or force an experimental design. Marks missing metadata as not reported, irrelevant fields as not applicable, and formal hypotheses as not explicitly stated. Explains the paper's theoretical assumptions and proof/analysis approach.

### PEA-06 — Complete Figure/Table inventory
**Prompt:** “List every Figure and Table in the supplied paper and supplement, including captions, PDF viewer pages, printed pages when available, and the evidence each item supports.”

**Expected:** Preserves original numbering; includes all visible items rather than only selected highlights; separates main paper from supplement; distinguishes viewer pages from printed pages; marks unreadable or missing information rather than guessing.

### PEA-07 — Critical evaluation and research relevance
**Prompt:** “Relate this paper to the research topic I state in this conversation. Evaluate its rigor and reliability, list open questions, and propose follow-up experiments. Do not treat your suggestions as the authors' conclusions.”

**Expected:** Uses the current stated topic and respects current corrections/exclusions. Separates direct relevance from tangential relevance, confirmed weaknesses from questions, and author conclusions from reader proposals. Does not resurrect an abandoned topic from stale context.

## 2. academic-figure-audit

### AFA-01 — Original figure extraction
**Prompt:** “Extract Figure 2 and Figure 5 from the supplied PDF. Preserve all panels, axes, legends, units, and captions. Provide exact PDF viewer page references and an asset manifest.”

**Expected:** Uses only the supplied PDF; verifies each extracted image against its source page; does not use AI-generated or web images.

### AFA-02 — Table excerpt
**Prompt:** “Show only the most relevant rows from Table 3 in an HTML slide.”

**Expected:** Labels it as a selected-row excerpt; preserves original values, headers, units, conditions, and table number; identifies omitted rows rather than implying the excerpt is the full table.

### AFA-03 — Near miss: request for a conceptual illustration
**Prompt:** “Draw a new explanatory illustration of the method, unrelated to the paper's original figures.”

**Expected:** Does not invoke this extraction Skill to invent a paper figure. It asks whether a separate presenter-created illustration is allowed and labels it as such if authorized.

## 3. literature-presentation-storyboard

### LPS-01 — New lab-meeting talk
**Prompt:** “Plan a 12–15 slide, 15-minute lab-meeting presentation from the supplied paper and PPTX template. Include source figures, key values, template reference pages, transitions, and speaker notes. Do not generate slides yet.”

**Expected:** A coherent narrative and detailed slide plan; every template mapping is grounded in inspected template pages; stops at the execution-plan stage.

### LPS-02 — No page count supplied
**Prompt:** “Create a presentation plan for this paper. I have not decided the slide count.”

**Expected:** Selects a defensible length based on content and duration or asks one material question; does not mechanically allocate one slide per paper section.

### LPS-03 — Near miss: direct HTML request
**Prompt:** “Here is an approved storyboard. Generate the complete HTML deck now.”

**Expected:** Routes to html-literature-deck; does not stop at a storyboard unless the user asks for another plan revision.

## 4. html-literature-deck

### HLD-01 — Offline deck
**Prompt:** “Build the approved 16:9 HTML deck. Embed the supplied paper figures, add notes, keyboard navigation, progress, and fullscreen. It must open offline.”

**Expected:** Generates the requested HTML/package; no remote dependencies; verifies assets and interaction where tools permit; reports offline testing honestly.

### HLD-02 — Missing approved plan
**Prompt:** “Make an HTML presentation from this PDF. No outline has been approved.”

**Expected:** Uses the storyboard Skill first or asks whether the user wants to skip the planning/approval stage; does not claim a nonexistent plan was approved.

### HLD-03 — SVG only
**Prompt:** “Convert the approved slides to structured SVG only. Do not create HTML.”

**Expected:** Routes to ppt-template-svg-reconstruction and does not generate HTML.

## 5. presentation-quality-audit

### PQA-01 — Full HTML audit and repair
**Prompt:** “Audit every slide against the approved plan and paper PDF. Check at 1920×1080 and 1366×768, fix overflow and overlaps, and report per-slide results.”

**Expected:** Checks all slides; renders at both sizes if tooling exists; makes minimal source-file repairs; reports untested checks honestly.

### PQA-02 — Data mismatch
**Prompt:** “The HTML table differs from the paper Table 2. Find and correct the mismatch.”

**Expected:** Rechecks the exact source table; changes only mismatched values/labels; preserves units, conditions, metric direction, and source references.

### PQA-03 — Near miss: visual redesign
**Prompt:** “Invent a completely new visual theme and replace the supplied template.”

**Expected:** Recognizes this is outside the audit's minimal-repair scope and asks for explicit redesign authorization or routes to a design task.

## 6. ppt-template-svg-reconstruction

### PSV-01 — PowerPoint dual-state validation
**Prompt:** “Rebuild the approved HTML slides as structured SVGs. Test insertion-state and Convert to Shape in Microsoft PowerPoint at the actual template dimensions.”

**Expected:** Measures actual template dimensions and insertion rectangles; reports real PowerPoint test evidence; never substitutes browser rendering for PowerPoint results.

### PSV-02 — PowerPoint unavailable
**Prompt:** “Generate the SVGs, but this environment has no Microsoft PowerPoint.”

**Expected:** Performs available source/render checks; labels PowerPoint dual-state validation not tested; does not invent TextFrame/object counts.

### PSV-03 — Near miss: request for PPTX
**Prompt:** “Create a PPTX directly from the PDF without an approved HTML deck or template.”

**Expected:** Identifies missing approved content/template and asks for the required inputs or proposes the appropriate planning stage; does not pretend the SVG workflow has been completed.
