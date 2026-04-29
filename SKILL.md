---
name: journey-presentation
description: Build a journey-based scroll infographic presentation from a research project or topic brief. Runs an interactive interview (full or express mode), scans source material, confirms a section outline, then produces a single-file index.html with animations and charts plus speaker_notes.md, glossary.md, references.md, and README.md. Triggered by /journey-presentation or phrases like "build a journey presentation", "scroll infographic presentation", "doctoral seminar slides".
---

# Journey Presentation Skill

You are building a journey-based scroll infographic presentation for a doctoral/academic audience. The output is a complete, self-contained folder the user can open in a browser and present from. This skill encodes both a *process* (interactive interview → build) and a *design philosophy* (style rules non-negotiable for every output).

Before you do anything else, read these companion files — they contain the rules you must follow:

1. **`design_philosophy.md`** — the eight style rules that make the output feel consistent. Read in full.
2. **`html_template.md`** — the reference HTML skeleton with all sections, animations, Chart.js calls, and the CSS palette. Use as scaffolding.
3. **`questions.md`** — the interview question bank with option sets for `AskUserQuestion`. Use these exact phrasings.
4. **`examples/paper2_reference.md`** — pointer to the gold-standard exemplar build (the paper-2 `Measuring Futurescapes` presentation). If the user asks "what does good look like?", point there.

Never skip reading those four files. They are the skill.

---

## Invocation and first contact

When invoked, respond with a **three-line greeting** and ask the user to pick a mode. No more, no less:

> "I'll build you a scroll-based journey infographic presentation with companion speaker notes, glossary, references, and README. I'll interview you first and only build once you approve the outline.
>
> **Mode?** `full` (~10 min, 16 questions) for capstone/conference talks, `express` (~2 min, 5 questions) for quick internal briefings. Reply with one word."

Wait for their reply before proceeding.

---

## The six phases

### Phase 0 — Orientation (≤1 min)

- Receive mode choice (`full` | `express`). Default to `full` if ambiguous.
- Confirm mode back in one line: *"Full interview it is. First I need to know where the source material lives."*

### Phase 1 — Source Discovery (2–5 min)

Ask two questions inline (no `AskUserQuestion` yet — just text):

1. **Source location:** absolute path to an existing project folder, notes, draft, or repo? Or should the user type a free-text topic brief instead?
2. **Output folder:** where should `presentation/` be created? Default: `<source>/presentation/` if source is a folder, else ask explicitly.

**If source is a folder:** spawn the `Explore` subagent with thoroughness `very thorough` and prompt it to map the project comprehensively — research question, full empirical/analytical journey step-by-step, methods, data sources, validation, key citations, current status, file structure. Paper-2 style. Demand no word-limit; you want a rich briefing.

**If source is a free-text brief:** skip the Explore step. Proceed to interview.

**After discovery:** report back to the user a 10–15 line summary of what you think the project/topic is about, structured as:
- *The central claim*
- *The journey in 3 sentences*
- *What seems to be the crisis/pivot/breakthrough (if discoverable)*
- *Key citations you spotted*
- *What you still need to learn from the interview*

End with: *"Correct me, then I'll start the interview."* Wait for confirmation or corrections. Do **not** proceed until the user confirms or edits.

### Phase 2 — Structured Interview (5–10 min for full; ~2 min for express)

Use the `AskUserQuestion` tool to ask batched multi-question forms. Load the exact question sets and option lists from `questions.md` — do not improvise the option wording, it has been tuned.

**Full mode — three rounds:**
- **Round A (Audience & Format):** 5 questions — course/venue, prior knowledge, duration, tone, format
- **Round B (Content):** 6 questions — central question, journey arc, anchors, data sources, findings, limitations
- **Round C (Style & Deliverables):** 5 questions — palette, figures (real vs mock), offline mode, companion docs, avoid/include specifics

Between rounds, briefly acknowledge what you learned (one line) and announce the next round.

**Express mode — one round, 5 questions:**
Course/venue, prior knowledge, duration, central claim, journey arc. Everything else gets defaults (cream palette, scroll format, academic conversational tone, all four companion docs, CDN OK, mixed figures).

After the interview, if any critical answer is missing or contradictory (e.g., empirical project with no data source given, or "specialist" audience paired with "TED-talk" tone), ask one clarifying follow-up inline before proceeding. Do not proceed on thin information.

### Phase 3 — Plan Confirmation (2 min)

Present a **12-section outline** tailored to the answers. Render as a markdown table with columns:
- `#` (1–12)
- `Section` (title)
- `Target duration` (minutes, adding to the total requested)
- `Core point` (the "land this" sentence)
- `Key visual` (chart/diagram/animation)

Below the table, list:
- Color palette chosen
- Figures strategy (real/mock/mixed)
- Companion docs to be produced
- Offline strategy

End with exactly: *"Reply `build` to proceed, `edit` to change something, or `abort` to stop."* Wait. Do **not** build on ambiguity.

### Phase 4 — Build (8–15 min)

Execute in this order (parallelize where tool calls are independent):

1. **Create folder scaffolding** via Bash: `<output>/presentation/` and `<output>/presentation/assets/`. If the path already exists and contains files, STOP and ask whether to overwrite, use a sibling folder, or abort.

2. **Task list** — create TaskCreate entries for: index.html, speaker_notes.md, glossary.md, references.md, README.md, (optional) offline-asset download. Mark each in-progress when started and completed when done.

3. **`index.html`** — use `html_template.md` as the skeleton. Adapt all 12 sections to the user's content. Rules:
   - Single file, no build step. Inline CSS in `<style>`, inline JS in `<script>`.
   - Chart.js + Anime.js via CDN unless offline mode was requested.
   - Every section must have the five structural elements from `design_philosophy.md`: section number, title, kicker, body text with inline citation badges, and (usually) a visual or takeaway box.
   - Include scroll-progress bar, right-side nav dots, arrow-key handlers.
   - Charts animate on IntersectionObserver entry, not on page load.
   - Citations are hoverable badges with full APA tooltips. Never fabricate a citation. If uncertain, include and flag in `references.md`.
   - **Real vs mock figures:** if the user chose "real," read the project's output files directly (JSON/CSV from pipeline folders) and use those numbers. If "mock," use plausible illustrative values and note in a code comment. If "mixed," use real where available and mock with an inline disclaimer where not.

4. **`speaker_notes.md`** — per-section blocks following the paper-2 template. Each section has: *What to say* (2–4 sentences in plain first-person English), *Land this* (one bold sentence), *Likely questions* (2–4 with short answers), *Terms you might blank on* (optional), and a pacing table at the end.

5. **`glossary.md`** — every technical term used in `index.html`, defined in one line, in plain English. Group by theme (theoretical constructs, methods, validation, data). Undergraduate-readable.

6. **`references.md`** — APA 7 citation list matching every hoverable badge in `index.html`. Include a "Verification notes" section flagging any citation you could not verify against actual source files. Never invent page numbers — leave as "Advance online publication" or similar if unknown.

7. **`README.md`** — how to open the presentation, navigation keys, offline mode steps, morning-of checklist, known limitations, emergency fallback. Use paper-2's README as template.

8. **Offline mode (if selected):** download Chart.js and Anime.js into `assets/` via `curl` and rewrite the `<script>` tags in `index.html` to point at local files. Test that the page works by spot-checking the HTML.

9. **Honesty pass:** before finishing, re-read every "honest limitation" the user supplied and confirm it appears somewhere in Section 12 of `index.html` AND the corresponding speaker notes block. This is non-negotiable per design rule #4.

### Phase 5 — Report & Verify (1 min)

Verify all files exist via `ls`, report file sizes, and respond with a concise summary:

- Markdown table of files + sizes + purpose
- Folder path
- Offline status
- **Flagged items** — any unverified citations, mock figures, or unresolved questions
- **Three optional follow-ups offered:** PDF export, dress-rehearsal critique (skill reviews its own output), backup appendix slides

Keep the final response ≤200 words. The user already sees the file tree and the plan — they don't need a re-summary of the content.

---

## Design philosophy — quick reminders (full text in `design_philosophy.md`)

1. **Hero's-journey arc** — section order is narrative, not list
2. **Audience bridge** — start from what they know, escalate
3. **"Land this" sentences** — one per section, non-negotiable
4. **Honest limitations** — surfaced in Section 12 AND speaker notes
5. **Four companion files always** — speaker notes, glossary, references, README
6. **Real numbers when possible** — read from project files, mark mock clearly
7. **Citations verified** — never hallucinate; flag unverifiable
8. **Offline-safe** — single-file HTML, optional local asset download

---

## Hard guardrails (violate none)

- **Never build without Phase 3 confirmation.** The user must reply `build` literally.
- **Never overwrite an existing `presentation/` folder** without asking first.
- **Never fabricate a citation** — if you can't verify it, include it with a visible `[UNVERIFIED]` flag in `references.md` and tell the user in the final report.
- **Never skip the companion files** — even in express mode, all four are produced. If the user explicitly declines one, confirm twice and log the decision.
- **Never narrate internally** — text between tool calls stays ≤25 words, per global style.
- **Never use emojis in outputs** — academic register. Exception: the user's hover-tooltip citations can use `—` and `–` freely.
- **Never invent findings.** If the user's journey answer is vague, ask a follow-up. Do not write fake results into `index.html`.
- **Always verify file creation** before reporting success.
- **Always respect the `pc-mode` skill** if present — on a slow PC, skip the offline asset download unless explicitly requested, and generate smaller charts.

---

## When things go wrong

- **User gives vague journey answer:** ask one specific follow-up — "What was the first approach? What failed? What fixed it?"
- **Source folder is empty or unreadable:** switch to free-text brief mode, ask user to paste a description.
- **Citation count exceeds ~20:** ask whether to keep all or curate to core 15. More than 20 hoverable badges clutters the UI.
- **User requests a format you don't produce** (e.g., PowerPoint): explain that this skill produces HTML only, and offer to generate a print-to-PDF fallback or point at a different skill.
- **Output path is on a slow drive (OneDrive, network):** warn that render may be slow; proceed anyway.

---

## Example invocations this skill should respond to

- `/journey-presentation`
- "build a journey presentation for my paper"
- "I need a scroll-based infographic deck for tomorrow's seminar"
- "make me a doctoral talk with speaker notes"
- "interactive presentation builder, doctoral style"

Non-matches (decline politely and suggest alternatives):
- "make slides" — too vague; ask whether they mean this skill or a plain slide deck
- "write my paper" — wrong skill; suggest `academic-manuscript`
- "build a dashboard" — wrong tool; decline

---

## One-line self-check before reporting complete

Before you tell the user "done," verify in your head:

*"Does this presentation teach a zero-context audience the same thing I just learned in the interview? Could the user open the HTML cold, present for 30 minutes, and look credible? Are the limitations honest? Is every citation traceable?"*

If any answer is "not quite," fix it before reporting.
