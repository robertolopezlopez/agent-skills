---
name: cv-tailor-cleanup
description: Audit a CV produced by cv-tailor, including after the user's own adjustments. Rank sections, bullets, skill entries and projects to cut or summarize. Offer numbered choices before any edit and stay read-only until the user picks.
---

# CV Tailor Cleanup

Find low-value CV content. Offer cuts and summaries. Change nothing until the user selects.

This skill runs after `cv-tailor` and any later user edits. The current source is the draft to audit. The run brief supplies the posting and the requirement matrix.

## When to Use

- A `cv-tailor` CV exists, including one the user edited afterwards.
- The draft is over its page budget, reads long, or repeats itself.
- The user asks what to cut, trim, or whether a section earns its space.

## When Not to Use

- Tailoring, rewriting bullets, or building PDFs; use `cv-tailor`.
- Job searches, cover letters, or application tracking.

## Inputs

- The current CV source (LaTeX or equivalent), plus the PDF when present.
- `cv-tailor` provenance: a run artifact or brief beside the CV, a tailored variant branch or filename, or the user's statement.
- The CV repository's page budget and `AGENTS.md`/`README` conventions.
- Optional constraints: keep a section, target length, must-keep evidence.

## Workflow

1. **Confirm the line.** Check provenance. If it is absent, ask once whether `cv-tailor` produced the draft. Without a yes, stop and point to `cv-tailor`.
   - Read the brief and the requirement matrix. Diff the source against them. Do not refetch a cached posting.
   - Later user edits win. Audit them as written and never revert them. Note any matrix row they leave uncovered.
2. **Inventory.** Extract sections, bullets, skill rows and projects with file:line references, not from PDF text alone. One row per item: location, text, length in lines, section.
3. **Judge each item and the thread.** Keep an item only on one of three grounds. It serves a required posting item. It anchors chronology for a period. It carries evidence no other item carries. Otherwise cut.
   - Summarize when the evidence matters but the detail does not. Two or more lines become one. A skill row folds into a bullet. A project compresses to its outcome.
   - Read the draft top to bottom as one story. Flag topic jumps, timeline breaks, a section that contradicts the summary, and references a cut would strand.
   - Fix order before adding a bridge sentence. Offer both as rows, not edits.
4. **Rank cuts.** Take the largest saving with the least evidence loss. Common candidates: duplicated technology lists, bullets that restate the same work, skills no requirement uses and no bullet proves. Also pre-career roles unless they anchor the timeline, irrelevant awards, talks and interests, and anything older than roughly ten years the posting does not ask for.
5. **Offer.** Present a numbered table grouped by verdict (`cut`, `summarize`, `keep`, `flow`), ordered by saving. Each row gives the location, a one-line reason, lines or fraction of a page saved, and the evidence lost.
   - `flow` rows state the jump and the fix: reorder, bridge, or merge.
   - Flag any cut that removes the only chronology anchor, the only support for a required item, or a measured outcome. Mark those `keep`.
   - Add one recommended set. It must fit the page budget and read as one narrative.
6. **Wait.** Ask the user to choose by number. Apply nothing before the choice, including obvious cuts.
7. **Hand off.** Give the numbered picks and their locations to the `cv-tailor` writer, which owns CV edits. Send no rewritten text.
   - The writer applies them and rebuilds through `latex-to-pdf`.
   - Re-check the budget, chronology and matrix gaps. Report what changed.
   - Offer another round only if the budget still misses.

## Validation

- Every recommendation cites a source location and states its evidence cost.
- No cut removes the last date range covering a period, the only support for a required item, or a supported metric.
- Savings are measured from the source, not the PDF. The recommended set fits the page budget when one exists.
- The proposed result reads as one narrative. Order is chronological or requirement-led. No jump between unrelated topics. No section contradicts the summary. No reference is stranded by a cut.

## Outputs

Return the inventory, the ranked offer, the recommended set, open questions, and where the report was stored. Store the report in the `cv-tailor` run artifact when one exists. Otherwise keep it in the conversation.

After the user chooses, return the writer's applied changes, the rebuilt page count, and any gap the cut opened. Never return a rewritten CV from this skill.

## Companion Skills

Use `cv-tailor` for tailoring, edits, and writer/reviewer ownership. Use `latex-to-pdf` for rebuilds.

## Safety Notes

Read-only by default. Never edit the CV, invent or reword evidence, or apply a cut without a user choice. Preserve user-authored content unless the user selects it for removal. Honor no-persistence requests.
