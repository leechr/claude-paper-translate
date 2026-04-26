# Agent Design Document: Korean Academic Paper PDF Translator

---

## 1. Task Context

### Background & Purpose

This agent system automates the translation of Korean academic papers (PDF) into English, producing a cleanly formatted, archivable English PDF that preserves the original document layout as faithfully as possible.

### Scope

- **In scope**: Single-paper batch translation with parallel Claude translation, figure/table extraction, layout reconstruction
- **Out of scope**: Multi-paper batch jobs, OCR of scanned (non-text-layer) PDFs, translation of image-embedded text

### Input / Output

|            | Definition                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------ |
| **Input**  | A Korean academic paper in PDF format with a text layer (not a scanned image)                          |
| **Output** | An English PDF reconstructed with the same layout, with extracted images embedded, saved to `/output/` |

### Constraints

- The PDF must have a machine-readable text layer (PyMuPDF must be able to extract text)
- Translation quality targets academic register (formal, field-appropriate terminology)
- Layout reconstruction must preserve column structure, heading hierarchy, and figure/table placement
- Human review gates at two points block automated continuation until explicitly approved
- Parallel translation sub-agents must not exceed Claude API concurrency limits (default cap: 5 parallel agents)

### Key Terminology

| Term                  | Definition                                                                               |
| --------------------- | ---------------------------------------------------------------------------------------- |
| **Text block**        | A bounding-box region of text extracted by PyMuPDF, with coordinates and font metadata   |
| **Chunk**             | A logically grouped set of text blocks assigned to one translation agent instance        |
| **Layout metadata**   | Page number, bounding box (x0, y0, x1, y1), font size, font name per text block          |
| **Human review gate** | A workflow pause point requiring explicit human approval or correction before proceeding |

---

## 2. Workflow Definition

### High-Level Flow

```
[START]
   │
   ▼
Stage 1: PDF Ingestion & Structure Analysis          ← Script
   │
   ▼
Stage 2: Image / Figure / Table Extraction           ← Script
   │
   ▼
Stage 3: ⛔ HUMAN REVIEW GATE — Image Completeness   ← Human
   │  (approve / flag missing extractions)
   ▼
Stage 4: Text Chunking for Parallel Translation      ← Script
   │
   ▼
Stage 5: Parallel Translation (N sub-agents)         ← LLM (parallel)
   │
   ▼
Stage 6: Chunk Validation & Merge                    ← LLM self-check + Script
   │
   ▼
Stage 7: PDF Reconstruction                          ← Script (+ LLM for text fitting)
   │
   ▼
Stage 8: ⛔ HUMAN REVIEW GATE — Final Translation    ← Human
   │  (approve / annotate corrections)
   ▼
Stage 9: Targeted Patch & Re-render                  ← LLM + Script
   │
   ▼
[END] → /output/final_paper_en.pdf
```

---

### Stage-by-Stage Specification

#### Stage 1 — PDF Ingestion & Structure Analysis

**What happens**: PyMuPDF reads the PDF and extracts the full document structure — all text blocks with bounding boxes, font sizes, and page positions. Column layout is inferred from block x-coordinates (single vs. two-column).

**Agent vs. Script**: Script only. No LLM judgment needed.

**Success Criteria**:

- All pages processed without error
- Each text block has valid bounding box coordinates and a non-empty text string
- Document structure metadata saved to `/output/stage1_structure.json`

**Validation Method**: Schema validation on the output JSON (required fields: `page`, `bbox`, `text`, `font_size`, `font_name`)

**Failure Handling**: Auto-retry once. If still failing, escalate — likely a scanned PDF without a text layer.

---

#### Stage 2 — Image / Figure / Table Extraction

**What happens**: PyMuPDF identifies image regions and table bounding boxes by page. Each figure/table is cropped and saved as a PNG to `/output/extracted_images/`. A manifest JSON logs each extracted asset with its page number and bounding box.

**Agent vs. Script**: Script only (image rendering via PyMuPDF's page.get_pixmap with clip region).

**Success Criteria**:

- All detected image/figure regions saved as individual PNG files
- Manifest file `/output/stage2_image_manifest.json` created with one entry per extracted asset

**Validation Method**: Rule-based — manifest entry count must match detected region count; each PNG must be non-zero bytes.

**Failure Handling**: Auto-retry individual failed crops (up to 2 retries). Log failures with region coordinates. Do not block overall flow for individual crop failures — proceed to human review with a warning.

---

#### Stage 3 — Human Review Gate: Image Completeness

**What happens**: The workflow pauses. The agent presents the extracted images and manifest to the human reviewer through file-based review with manual inspection, asking them to confirm:

1. All figures and tables were captured
2. No critical content is missing or cropped incorrectly

**Agent vs. Script**: Human judgment. Agent surfaces the manifest and image files in a reviewable format, then waits.

**Success Criteria**: Human explicitly approves through file-based review, or provides a list of corrections (missing regions specified by page + approximate bounding box).

**Validation Method**: Human review via file inspection.

**Failure Handling**:

- If corrections are requested → re-run extraction for flagged regions (manual bounding box override) → re-present for approval
- Maximum 2 correction rounds before escalating to manual extraction

---

#### Stage 4 — Text Chunking for Parallel Translation

**What happens**: The extracted text blocks from Stage 1 are grouped into logical chunks for parallel translation. Chunking follows document section boundaries (Abstract, Introduction, Section N, References, etc.) inferred from font-size hierarchy. Each chunk is sized to stay within ~3,000 tokens to fit comfortably in a single agent's context. A chunk manifest is written to `/output/stage4_chunks/`.

**Agent vs. Script**: Primarily script (token counting, block grouping by section). LLM is used once to identify section boundary markers from a sample of the text if font-size heuristics are ambiguous.

**Success Criteria**:

- No chunk exceeds 3,500 tokens
- Every text block from Stage 1 belongs to exactly one chunk
- Each chunk file includes layout metadata for its blocks (preserved from Stage 1)

**Validation Method**: Rule-based — token counts, complete coverage check.

**Failure Handling**: Auto-adjust chunk boundaries if any chunk exceeds token limit (split at nearest paragraph boundary).

---

#### Stage 5 — Parallel Translation

**What happens**: The orchestrator implements a queue-based system with dynamic load balancing to manage translator sub-agents. Chunks are added to a translation queue, and up to 5 translator sub-agents are spawned dynamically based on availability and processing capacity. Each sub-agent receives its chunk's Korean text and the layout metadata, and returns translated English text mapped to the same block IDs.

**Agent vs. Script**: LLM (translator sub-agent). This is the primary LLM judgment stage.

**Key translation requirements passed to each agent**:

- Preserve academic register and formal tone
- Do not translate proper nouns (author names, institution names, dataset names)
- Preserve all mathematical notation and formulas as-is
- Maintain section heading levels
- If terminology is ambiguous, favor the more common English academic term and flag it with `[REVIEW]`

**Success Criteria** (per chunk):

- All block IDs in input are present in output
- Output contains no Korean characters (complete translation)
- Flagged terms (`[REVIEW]`) are listed in a separate field for human awareness

**Validation Method**: LLM self-validation — each translator agent runs a self-check pass before returning output, confirming completeness and register.

**Failure Handling**:

- If self-check fails → auto-retry that chunk once
- If retry fails → escalate to main agent to re-translate that chunk with a simplified prompt
- Maximum 2 retries per chunk

---

#### Stage 6 — Chunk Validation & Merge

**What happens**: The main agent collects all translated chunks and performs cross-chunk consistency verification to ensure uniform terminology and translation quality across all chunks. The system validates completeness and merges chunks back into a single ordered document structure. All `[REVIEW]` flags are aggregated into `/output/review_flags.txt` for the human reviewer.

**Agent vs. Script**: Script for merge and coverage check. LLM for comprehensive consistency verification (verify that terminology is consistent across chunks and overall translation quality meets academic standards).

**Success Criteria**:

- All chunk IDs accounted for in the merged output
- Merged document block count matches Stage 1 block count
- Cross-chunk terminology consistency verified
- Translation quality meets academic standards

**Validation Method**: Rule-based (coverage) + LLM self-validation (terminology and quality).

**Failure Handling**: If any chunk is missing → re-trigger that sub-agent. If terminology inconsistency is found → implement automatic fallback mechanisms including re-translation with enhanced context or escalation to human review for critical inconsistencies.

---

#### Stage 7 — PDF Reconstruction

**What happens**: ReportLab reads the merged translation and layout metadata to reconstruct the English PDF with exact layout replication. For each page:

1. Text blocks are placed at their original bounding box positions with matching font sizes
2. Extracted images (from Stage 2) are re-embedded at their original positions
3. Multi-column layouts are respected using the column structure inferred in Stage 1
4. Font styles, sizes, and positioning are preserved exactly as in the original

If translated text is longer than the original bounding box allows, the agent uses LLM judgment to lightly condense the text to fit without losing meaning, prioritizing layout fidelity over compression.

**Agent vs. Script**: Primarily script (ReportLab layout engine). LLM is invoked only when text overflow is detected (condensing judgment).

**Font Matching Strategy**: PyMuPDF extracts the font name and whether it is embedded for each text block in Stage 1. The rebuilder attempts to re-embed the same font if it was embedded in the original PDF; otherwise it falls back to the closest system font available (e.g., Times New Roman for serif body text, Arial/Helvetica for sans-serif). Fallback substitutions are logged to `/output/font_substitution_log.txt`.

**Success Criteria**:

- Output PDF page count matches input PDF
- All text blocks placed; no block overflow remaining after condensation
- All extracted images embedded at correct positions
- PDF is valid and openable
- Font substitution log written (even if empty)

**Validation Method**: Rule-based (page count, block placement coverage) + schema validation (PDF validity check via PyMuPDF re-read).

**Failure Handling**: If a block cannot be placed after LLM condensation → place text in a slightly smaller font (one step) and log. If PDF is invalid → escalate immediately.

---

#### Stage 8 — Human Review Gate: Final Translation Quality

**What happens**: The workflow pauses. The agent presents the reconstructed PDF and the `review_flags.txt` to the human reviewer through file-based review with manual inspection. The human:

1. Reviews overall translation quality and layout by examining the files directly
2. Annotates specific passages for correction (by page number + approximate block location + instruction) via file annotations or separate correction documents

**Agent vs. Script**: Human judgment. Agent surfaces the PDF path and flags file for file-based inspection.

**Success Criteria**: Human approves through file-based review, or provides a structured correction list (page, location, instruction).

**Validation Method**: Human review via file inspection.

**Failure Handling**: Corrections feed directly into Stage 9. If corrections are extensive, consider re-running full translation from Stage 5 with updated instructions.

---

#### Stage 9 — Targeted Patch & Re-render

**What happens**: For each human-annotated correction, the main agent locates the relevant block(s) in the merged document, re-translates or edits only those passages per the human's instructions, and re-runs the affected pages through ReportLab to produce the final PDF.

**Agent vs. Script**: LLM for re-translation/editing of flagged blocks. Script for targeted page re-render.

**Success Criteria**:

- Only flagged blocks are modified; all other blocks remain unchanged
- Re-rendered pages pass the same validation as Stage 7
- Final PDF saved to `/output/final_paper_en.pdf`

**Validation Method**: Rule-based (unchanged block diff check) + LLM self-validation (correction quality).

**Failure Handling**: Auto-retry each patch once. If correction cannot be applied cleanly → escalate to human with a specific question.

---

## 3. Implementation Specs

### Folder Structure

```
/project-root
├── CLAUDE.md                              # Main orchestrator instructions
├── /.claude
│   ├── /skills
│   │   ├── /pdf-extractor
│   │   │   ├── SKILL.md                  # How to use PyMuPDF for text + structure extraction
│   │   │   └── /scripts
│   │   │       └── extract_structure.py  # Extracts text blocks + layout metadata → stage1_structure.json
│   │   ├── /image-cropper
│   │   │   ├── SKILL.md                  # How to detect and crop figure/table regions
│   │   │   └── /scripts
│   │   │       └── crop_images.py        # Crops image regions → /output/extracted_images/ + manifest
│   │   ├── /text-chunker
│   │   │   ├── SKILL.md                  # How to chunk by section + token limit
│   │   │   └── /scripts
│   │   │       └── chunk_text.py         # Groups blocks into chunks → /output/stage4_chunks/
│   │   ├── /pdf-rebuilder
│   │   │   ├── SKILL.md                  # How to reconstruct PDF with ReportLab
│   │   │   └── /scripts
│   │   │       └── rebuild_pdf.py        # Assembles final PDF from translated blocks + images
│   │   └── /patch-applier
│   │       ├── SKILL.md                  # How to apply targeted corrections and re-render pages
│   │       └── /scripts
│   │           └── apply_patch.py        # Modifies specific blocks + re-renders affected pages
│   └── /agents
│       └── /translator
│           └── AGENT.md                  # Translation sub-agent instructions
├── /output
│   ├── stage1_structure.json             # Full text block + layout metadata
│   ├── stage2_image_manifest.json        # Extracted image index
│   ├── /extracted_images/                # PNG crops of all figures/tables
│   ├── /stage4_chunks/                   # One JSON file per translation chunk
│   ├── /translated_chunks/               # Returned translations from sub-agents
│   ├── stage6_merged.json                # Full merged translated document
│   ├── review_flags.txt                  # Aggregated [REVIEW] flags for human
│   ├── font_substitution_log.txt         # Font fallback record from Stage 7
│   ├── draft_paper_en.pdf                # After Stage 7
│   └── final_paper_en.pdf                # After Stage 9 (final deliverable)
└── /docs
    └── /input                            # Place source Korean PDF here
```

**Performance Optimization**: The system is optimized for speed with asynchronous processing wherever possible. Queue-based chunk management allows for continuous processing without waiting for all chunks to complete, and caching mechanisms reduce redundant operations.

---

### CLAUDE.md — Key Sections (Outline Only)

1. **Role**: Orchestrator — manages stage sequencing, spawns translator sub-agents, handles human review gates
2. **Workflow state tracking**: How to read/write a `workflow_state.json` to resume after human gates
3. **Parallelism rules**: How to spawn translator sub-agents (max 5 concurrent), how to collect results
4. **Human gate protocol**: How to present deliverables, pause, and receive corrections
5. **Error handling policy**: Per-stage retry limits, escalation triggers
6. **Skill invocation index**: Which skill to call at each stage

---

### Agent Structure

**Single orchestrator + one reusable sub-agent type (parallelized)**

| Component                | Role                                                                                   |
| ------------------------ | -------------------------------------------------------------------------------------- |
| `CLAUDE.md` (Main Agent) | Orchestrates all stages; the only agent that invokes skills and spawns sub-agents      |
| `translator` (Sub-agent) | Single-responsibility: translate one chunk Korean→English; spawned N times in parallel |

Direct sub-agent to sub-agent calls are prohibited. All coordination routes through the main agent.

---

### Sub-agent Specification: `translator`

| Field                            | Detail                                                                                                    |
| -------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Role**                         | Translate one assigned chunk of Korean academic text into English, preserving structure                   |
| **Trigger**                      | Spawned by main agent once per chunk after Stage 4 completes                                              |
| **Input**                        | A single chunk JSON file path (containing block IDs, Korean text, layout metadata)                        |
| **Output**                       | A translated chunk JSON file to `/output/translated_chunks/chunk_N.json`                                  |
| **Data transmission**            | File-based (receives file path, writes result to file)                                                    |
| **Referenced skills**            | None — translation is performed directly by LLM                                                           |
| **Key instructions in AGENT.md** | Translation register rules, formula preservation, `[REVIEW]` flagging protocol, self-validation checklist |

---

### Skills Summary

| Skill           | Role                                                                                                                                                 | Trigger Condition |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| `pdf-extractor` | Extract text blocks + layout metadata from input PDF with enhanced metadata capture for exact layout replication                                     | Stage 1           |
| `image-cropper` | Detect and crop figure/table regions to PNG with quality verification                                                                                | Stage 2           |
| `text-chunker`  | Group text blocks into token-bounded chunks for parallel translation with queue-based management                                                     | Stage 4           |
| `pdf-rebuilder` | Reconstruct English PDF from translated blocks + images using ReportLab; exact layout replication with font matching from embedded PDF fonts         | Stage 7           |
| `patch-applier` | Apply targeted human corrections to specific blocks and re-render pages with speed-optimized processing                                               | Stage 9           |

---

### Processing Method by Stage

| Stage                  | Method                                                       | Agent or Script                                         |
| ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------- |
| 1 — PDF Ingestion      | Script (PyMuPDF)                                             | Script                                                  |
| 2 — Image Extraction   | Script (PyMuPDF crop)                                        | Script                                                  |
| 3 — Human Gate         | Pause + present files for file-based review                  | Human                                                   |
| 4 — Text Chunking      | Script (token count, section grouping) with queue management | Script (+ LLM fallback for ambiguous section detection) |
| 5 — Translation        | Parallel LLM (N sub-agents) with dynamic load balancing      | LLM                                                     |
| 6 — Validate & Merge   | Script (coverage) + LLM (cross-chunk consistency)            | Script + LLM                                            |
| 7 — PDF Reconstruction | Script (ReportLab) + LLM (overflow condensation)             | Script + LLM                                            |
| 8 — Human Gate         | Pause + present PDF for file-based review                    | Human                                                   |
| 9 — Patch & Re-render  | LLM (re-translation) + Script (page re-render)               | LLM + Script                                            |

---

### Main Deliverable

| File                        | Format                       | Location                     |
| --------------------------- | ---------------------------- | ---------------------------- |
| Final English PDF           | `.pdf` (ReportLab-generated) | `/output/final_paper_en.pdf` |
| Review flags (intermediate) | Plain text                   | `/output/review_flags.txt`   |

---

_This document serves as the implementation reference for Claude Code. Detailed prompt contents for CLAUDE.md, AGENT.md, and each SKILL.md are to be written during implementation._
