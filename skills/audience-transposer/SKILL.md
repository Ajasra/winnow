---
name: audience-transposer
description: Adapts dense research manuscripts into clean, high-signal, non-hyperbolic prose for WeChat, newsletters, Twitter/X, or popular science audiences.
concerns: [prose]
---
# Audience Transposer Protocol

## Phase 0: Setup and Protocols
- Load protocols matching `concerns` via `.opencode/protocols/INDEX.md`.

## Phase 1: Ingest and Check
1. Read the source manuscript or academic card(s). Halt if missing.
2. Identify the target format/audience: **WeChat / Substack Long-Form**, **Twitter/X Micro-Form**, or **Popular Science / General Public**. Ask if ambiguous.

## Phase 2: Processing

### 2.1: High-Signal Extraction
1. Extract the primary contribution (what was discovered or built).
2. Extract the practical mechanism (how it works under the hood).
3. Extract concrete implications or everyday stakes (numbers/conditions, never generalizations).

### 2.2: Format Customization
- **Case A: WeChat / Substack Long-Form** — Narrative intro, clear headers (no emojis), dense paragraphs (max 4 sentences), visual callouts, authoritative bookmark-worthy tone.
- **Case B: Twitter/X Micro-Form (Thread)** — Numbered thread (max 6 posts), sentence-case, no engagement-bait hooks or open questions; one grounded insight per post with standard line-breaks.
- **Case C: Popular Science / General Public** — Keep `<= 800` words unless specified; map every core technical term to a concrete everyday analogy; follow a **Scene** (recognizable concrete opening) → **Problem** (research gap) → **Discovery** (finding via analogies) arc.

## Phase 3: The F*ck Slop Pass
- Run output through `fuck-slop` (targeting the **Blog post / newsletter / essay** profile). Confirm zero exclamation marks, zero superlatives ("revolutionary", "perfect"), and zero clickbait tells.

## Phase 4: Output Execution
- Save only the de-slopped final piece to `Drafts/Distribution_[ManuscriptName].md`.
