---
name: cv-tailor-emphasis
description: Audit a CV produced by cv-tailor, including later user edits, against the job posting. Cut or summarize low-relevance content and highlight or elaborate the strongest evidence. Offer numbered choices and stay read-only until the user picks.
---

# CV Tailor Emphasis

Rebalance CV emphasis. Cut or compress what matters less. Surface and expand what proves the role. Change nothing until the user selects.

This skill runs after `cv-tailor` and any later user edits. The current source is the draft to audit. The run brief supplies the posting and the requirement matrix when one exists.

## When to Use

- A `cv-tailor` CV exists, including one the user edited afterwards.
- A supplied job description and CV need a relevance-focused pass.
- The draft is over its page budget, reads long, or repeats itself.
- Relevant evidence is buried or terse while weaker content takes space.
- The user asks what to cut, trim, summarize, highlight, elaborate, or emphasize.

## When Not to Use

- Tailoring from a base CV, rewriting bullets, or building PDFs; use `cv-tailor`.
- Job searches, cover letters, or application tracking.

## Inputs

- The current CV source (LaTeX or equivalent), plus the PDF when present.
- The job posting, or a `cv-tailor` run artifact with the cached posting and requirement matrix.
- Base CV, canonical profile, and explicit user facts for any elaboration; `STYLE.md` when present.
- The CV repository's page budget and `AGENTS.md`/`README` conventions.
- Optional constraints: keep a section, target length, must-highlight or must-keep evidence.

## Workflow

1. **Confirm the sources.**
   - Read the brief and requirement matrix when present. Use the supplied posting when no brief exists; build a compact requirement list with verbatim requirements, required/nice weight, and intensity words.
   - Do not refetch a cached posting.
   - Later user edits win. Audit them as written and never revert them. Note any matrix row they leave uncovered.
   - Treat unavailable profile or base-CV details as a limit on elaboration, not as room to invent evidence.
2. **Inventory.** Extract sections, bullets, skill rows, and projects with file:line references, not from PDF text alone. One row per item: location, text, length in lines, section.
3. **Map relevance and judge each item and the thread.**
   - Map each item to a required or nice-to-have posting item, or to none. Identify direct proof, partial support, chronology only, and low relevance.
   - Keep an item only on one of three grounds. It serves a required posting item. It anchors chronology for a period. It carries evidence no other item carries. Otherwise propose a cut.
   - Flag buried evidence that directly proves a required item. Also flag sparse relevant evidence that would be stronger with grounded detail.
   - Summarize when the evidence matters but the detail does not. Two or more lines become one. A skill row folds into a bullet. A project compresses to its outcome. A low-relevance item stays when it anchors chronology or carries unique evidence.
   - Read the draft top to bottom as one story. Flag topic jumps, timeline breaks, a section that contradicts the summary, and references a cut would strand.
   - Fix order before adding a bridge sentence. Offer both as rows, not edits.
4. **Form proposals.**
   - `highlight`: move proven evidence earlier, into a higher-signal section, or to the opening of a bullet. No new claim.
   - `elaborate`: add grounded scope, mechanism, scale, or outcome to relevant evidence. Cite the profile, base CV, or explicit user fact that supports each addition. Missing support becomes an evidence gap, not a proposal.
   - `summarize`: compress content that still earns space. Keep the fact that proves the requirement, the chronology anchor, or the unique evidence.
   - `cut`: remove content that meets none of the keep grounds.
   - `keep`: leave high-value content unchanged.
   - `flow`: reorder, bridge, or merge to fix the thread.
   - Never propose both `elaborate` and `summarize` or `cut` for the same item. Pair expansions with compressions when needed so the selected set fits the page budget.
5. **Offer.** Present a numbered table grouped by verdict (`highlight`, `elaborate`, `summarize`, `cut`, `keep`, `flow`), ordered by relevance gain or space saved.
   - Each row gives the location, one-line reason, linked posting requirement, source evidence, and effect: lines added, lines or fraction of a page saved, or the order change.
   - State the evidence lost or added risk for every `summarize` or `cut`.
   - Flag any cut that removes the only chronology anchor, the only support for a required item, or a measured outcome. Mark those `keep`.
   - Add one recommended set. It must fit the page budget and read as one narrative.
6. **Wait.** Ask the user to choose by number. Apply nothing before the choice, including obvious highlights or cuts.
7. **Hand off.** Give the numbered picks and their locations to the `cv-tailor` writer, which owns CV edits. Send locations, intent, requirement, and evidence pointers. Send no rewritten text.
   - The writer applies them and rebuilds through `latex-to-pdf`.
   - Re-check the budget, chronology, matrix gaps, and every elaborated claim against its source.
   - Report what changed and any evidence gap left open. Offer another round only if the budget or emphasis still misses.

## Validation

- Every recommendation cites a source location and, when relevance-driven, the posting requirement it serves.
- Every `elaborate` row cites the source fact behind each added detail. No invented claim, metric, tool, or skill.
- No `cut` or `summarize` removes the last date range covering a period, the only support for a required item, or a supported metric.
- No item carries both an expansion and a compression proposal. The recommended set fits the page budget when one exists.
- Savings and additions are measured from the source, not the PDF.
- The proposed result reads as one narrative. Order is chronological or requirement-led. No jump between unrelated topics. No section contradicts the summary. No reference is stranded by a cut.

## Outputs

Return the inventory, relevance map, ranked offer, recommended set, evidence gaps, open questions, and where the report was stored. Store the report in the `cv-tailor` run artifact when one exists. Otherwise keep it in the conversation.

After the user chooses, return the writer's applied changes, the rebuilt page count, any gap the edit opened, and any proposed expansion the writer could not ground. Never return a rewritten CV from this skill.

## Companion Skills

Use `cv-tailor` for tailoring, edits, and writer/reviewer ownership. Use `latex-to-pdf` for rebuilds.

## Safety Notes

Read-only by default. Never edit the CV, invent or reword evidence, or apply a change without a user choice. Preserve user-authored content unless the user selects it for removal or change. Honor no-persistence requests.
