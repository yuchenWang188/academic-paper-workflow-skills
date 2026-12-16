---
name: academic-figure-audit
description: Locate, extract, verify, and package original figures and tables from a supplied research PDF for academic presentations. Use when a user needs paper figures, table transcription, figure manifests, PDF page references, or presentation-ready original visual assets.
metadata:
  author: yuchenWang188
  version: "1.0.0"
---

# Academic Figure Audit

## Purpose and boundaries

Create a traceable inventory of original research figures and tables and, when tools permit, extract the original assets from the supplied PDF. Preserve the paper's evidence exactly.

This Skill does not invent or redesign scientific visuals. It does not independently interpret the entire paper; use \`paper-evidence-analysis\` for broader evidence analysis and \`literature-presentation-storyboard\` for slide selection.

## Inputs

Required:
- The exact research PDF supplied by the user.

Optional:
- A list of figure/table numbers to extract.
- The approved slide execution plan.
- User-supplied Markdown or figure notes.

If the PDF is unavailable or the requested figure is not present, report that fact. Do not search the web for a replacement.

## Non-negotiable rules

- Use only the supplied paper PDF and its supplied supplement.
- Do not generate AI images, redraw plots, recreate diagrams, or use stock images.
- Do not change numerical values, labels, axis direction, units, legends, color meaning, uncertainty bars, or experimental conditions.
- Never crop away titles, captions, axis labels, tick labels, legends, panel labels, scale bars, or footnotes needed to interpret a figure.
- Keep main-paper figures and supplementary figures/tables clearly distinguished.
- Preserve the PDF viewer page number and the printed page number separately.
- If a figure is unreadable or a table is ambiguous, mark it “待核对”; do not infer missing content.

## Procedure

### 1. Locate the exact visual

For every requested visual:
1. Find the figure/table number in the supplied PDF or its parsed text.
2. Open the exact PDF viewer page.
3. Confirm the figure/table number and caption on the page image.
4. Record whether it spans one or multiple pages.
5. Identify whether the figure contains multiple labeled panels (a), (b), (c), etc.

Never assume the printed page equals the PDF viewer page.

### 2. Extract figures

When extraction tools are available:
- Prefer the original embedded image or vector artwork when it can be extracted without loss.
- Otherwise render the exact PDF page or exact figure region at a resolution suitable for projection. Use a higher resolution for dense labels and fine plots; inspect the result at its intended slide size.
- Keep one complete figure as one image asset whenever possible.
- Crop only to the figure's actual outer boundary. Preserve every panel and all interpretive labels.
- Do not split one figure into tiles or multiple image files merely to enlarge it.
- If the slide requires a detail crop, keep the complete original figure as the primary source and label the crop as a detail from that figure.
- Preserve aspect ratio. Never stretch a figure to fill a placeholder.
- Verify that the extracted asset opens and visually matches the source page.

If only a page-level raster is available, state that the image is a page render rather than a clean figure extraction.

### 3. Audit tables

For each table:
- Transcribe headers, row labels, values, units, footnotes, bold/underline conventions, and experimental conditions exactly.
- Preserve the original column order and metric direction.
- Distinguish a full-table transcription from a selected-row excerpt.
- If reformatting as HTML or editable text, compare each cell against the original PDF image.
- Do not sort rows, round values, change decimal precision, or omit qualifiers without explicit user approval.
- Keep main and supplementary table numbering unchanged.

### 4. Build the asset manifest

For each asset, record:
- Asset filename.
- Source paper title.
- Figure/table number and exact caption.
- PDF viewer page.
- Printed page, if visible.
- Main paper or supplement.
- Extraction method (embedded asset, vector extraction, page render, or manually transcribed table).
- Image dimensions and file format, when available.
- Whether all labels, legends, panels, axes, and footnotes are intact.
- Intended slide(s), if known.
- Any quality warning.

Use descriptive stable filenames, for example:
- \`fig-01-overview.png\`
- \`fig-04-method.pdf\`
- \`table-02-results-transcription.md\`

Do not claim an asset was extracted if only its source page was located.

### 5. Validate before handoff

For every image:
- Open the exported asset and compare it with the source PDF page.
- Check for clipped edges, missing labels, unreadable text, altered colors, and aspect-ratio distortion.
- Confirm that all multi-panel labels are present.
- Confirm the asset is from the specified paper, not a similarly titled source.

For every table:
- Recheck each displayed value against the PDF.
- Confirm all units, footnotes, and test conditions.
- Mark any uncertain cell explicitly.

## Deliverables

When file creation is supported, provide:
1. An \`assets/\` directory containing extracted original figures.
2. A \`figure-manifest.md\` inventory.
3. A \`tables/\` directory containing exact table transcriptions when requested.
4. A short report of missing, unreadable, or partially extractable visuals.

When file creation is not supported, provide the manifest and exact page references in the response; do not fabricate download links.

## Figure manifest template

| Asset | Paper visual | PDF viewer page | Printed page | Extraction method | Integrity status | Intended use |
|---|---|---:|---:|---|---|---|
| fig-01.png | Figure 1 | 4 | 3 | Embedded image | Verified | Slide 3 |

## Example trigger

“请从我上传的论文 PDF 中提取 Figure 1、Figure 4 和 Table 2。图片必须是论文原图，保留完整坐标轴、图例和注释，并提供 PDF 页码及提取清单。”
