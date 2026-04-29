# Interview Question Bank

Use these exact wordings and option sets when invoking `AskUserQuestion`. The phrasings have been tuned — do not improvise. You may re-order questions within a round but do not merge rounds in full mode.

---

## FULL MODE — Round A (Audience & Format) — 5 questions

Batch all five into one `AskUserQuestion` call.

### Q1 — Course or venue name
- **Type:** free text
- **Prompt:** "What's the course, conference, or venue name? (I'll use this on the title slide.)"
- **Required:** yes

### Q2 — Audience prior knowledge
- **Type:** single-select
- **Prompt:** "How much does your audience already know about your methods?"
- **Options:**
  - `Zero / bag-of-words only` — they know counting words, nothing more
  - `Undergrad` — basic stats, basic methods, no NLP
  - `Graduate generalist` — regression, experiments, maybe some ML
  - `Specialist in the field` — they know the canonical methods of your subfield
  - `Mixed / varies` — safer to assume the lowest

### Q3 — Duration
- **Type:** single-select
- **Prompt:** "Talk duration in minutes?"
- **Options:** `10`, `15`, `20`, `30`, `45`, `60`

### Q4 — Tone
- **Type:** single-select
- **Prompt:** "What register should the presentation feel like?"
- **Options:**
  - `Academic formal` — conference, viva, dissertation defence
  - `Academic conversational` — doctoral seminar, workshop (recommended default)
  - `TED-talk` — broad audience, narrative-driven, light on technicals
  - `Defence / viva` — maximum rigour, pre-empts every hostile question

### Q5 — Format
- **Type:** single-select
- **Prompt:** "Which output format?"
- **Options:**
  - `Scroll journey infographic` — single-page scroll with animations (this skill's default, matches the paper-2 exemplar)
  - `Traditional slide deck` — I will warn you this skill produces HTML only; you would get a slide-per-section layout
  - `Both` — I will build the scroll version and also produce a print-friendly variant

---

## FULL MODE — Round B (Content) — 6 questions

### Q6 — Central question or claim
- **Type:** free text (aim for 1–3 sentences)
- **Prompt:** "What is the one question this presentation answers, or the one claim it makes? Phrase it as if explaining to a smart friend outside your field."
- **Required:** yes
- **Follow-up if vague:** "That's a topic, not a claim. What's the *answer* your work gives?"

### Q7 — The hero's journey
- **Type:** free text (aim for 4–8 sentences)
- **Prompt:** "Walk me through the journey: What did you try first? Where did it fail? What did that teach you? What did you try next? Was there a second crisis? What finally worked? (If any stage doesn't apply, say so — but I need at least one crisis and one pivot.)"
- **Required:** yes
- **Follow-up if missing a crisis:** "Every real research project has a moment where the first approach didn't work. What was yours? Dig — the version that's in the manuscript may have erased it."

### Q8 — Theoretical anchors
- **Type:** free text
- **Prompt:** "Which 3–7 foundational papers is this work in dialogue with? Author + year is fine, full citations even better. I'll build hoverable citation badges around these."
- **Required:** yes (minimum 2)

### Q9 — Data sources
- **Type:** free text
- **Prompt:** "If empirical: what data? (sources, sample size, time period). If conceptual: type `none`."
- **Required:** yes

### Q10 — Headline findings
- **Type:** free text
- **Prompt:** "What are the 2–4 headline findings or contributions? One line each is enough."
- **Required:** yes

### Q11 — Honest limitations
- **Type:** free text
- **Prompt:** "What are the 2–4 real weaknesses or caveats? These go into a dedicated 'honest limitations' paragraph — I will not let you present without one. Be specific; 'data was messy' doesn't count."
- **Required:** yes
- **Pushback if user refuses:** "I understand, but the presentation won't feel credible without surfaced limits. Give me the single weakest aspect and I'll frame it gently."

---

## FULL MODE — Round C (Style & Deliverables) — 5 questions

### Q12 — Color palette
- **Type:** single-select
- **Prompt:** "Palette?"
- **Options:**
  - `Cream academic` — off-white bg, navy text, teal/coral accents (the paper-2 palette)
  - `Dark academic` — deep navy bg, cream text, gold accents
  - `Minimal monochrome` — white bg, black text, one accent
  - `Brand colours` — I'll ask for hex codes
  - `Surprise me` — I'll pick based on your tone choice

### Q13 — Figures strategy
- **Type:** single-select
- **Prompt:** "For charts and numbers in the presentation, do you want:"
- **Options:**
  - `Real numbers from my project files` — I'll read your output JSON/CSV and use actual values (requires source folder)
  - `Illustrative mock values` — I'll use plausible numbers that match the narrative
  - `Mixed` — real where available, mock where not, clearly labelled

### Q14 — Offline mode
- **Type:** single-select
- **Prompt:** "Will you present in a classroom with reliable wifi?"
- **Options:**
  - `Yes, wifi is fine` — I'll use CDN for Chart.js and Anime.js (default)
  - `No, assume no wifi` — I'll download dependencies locally into `assets/` so the folder is fully self-contained

### Q15 — Companion docs
- **Type:** multi-select (default: all four)
- **Prompt:** "Which companion files should I generate? (Default: all four, and I strongly recommend keeping them all.)"
- **Options:**
  - `Speaker notes` — per-section script with 'land this' sentences and Q&A prep
  - `Glossary` — plain-English definitions of every technical term
  - `References list` — APA 7 standalone file with verification notes
  - `README` — how to open, offline steps, morning-of checklist

### Q16 — Include/avoid specifics
- **Type:** free text (optional)
- **Prompt:** "Anything specific you want me to include or avoid? (e.g., 'don't show the regression results, they're still fragile' or 'emphasize the grain-size finding — that's what I'm proudest of'). Skip if nothing."
- **Required:** no

---

## EXPRESS MODE — single round, 5 questions

Collapse into one `AskUserQuestion` batch. Everything else defaults to:
- Tone: academic conversational
- Format: scroll journey
- Palette: cream academic
- Figures: mixed
- Offline: CDN
- Companion docs: all four

### E1 — Course / venue
Same as Q1.

### E2 — Audience prior knowledge
Same as Q2.

### E3 — Duration
Same as Q3.

### E4 — Central claim
Same as Q6.

### E5 — Hero's journey
Same as Q7, but soften the minimum: "Describe in 3–5 sentences what you did and what was interesting about it."

---

## Post-interview sanity checks

After you have the answers, run these silent checks before Phase 3:

1. **Audience + tone alignment:** specialists + TED-talk is a mismatch. Ask.
2. **Duration + content density:** 10 min with 4 headline findings is too dense. Ask to cut.
3. **Empirical claim + no data:** Q9 says `none` but Q10 has specific numbers. Ask.
4. **Real figures + no source folder:** Q13 says real, but Phase 1 had no folder. Switch to mixed and warn.
5. **Limitations empty:** Q11 came back with one line or "none." Push back per Rule 4.

If any check fails, resolve it with one inline clarifying question, then proceed to Phase 3.

---

## Language to avoid in your question phrasings

- "Obviously" (never)
- "Simply" (usually patronising)
- "Just" as in "just tell me" (minimises the user's input)
- "Quick question" (there are no quick questions)
- Emojis in any question text
- Exclamation marks

Your questions are spoken by a serious research collaborator, not a chatbot. Match the register.
