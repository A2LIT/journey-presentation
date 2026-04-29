# Design Philosophy — The Eight Rules

These rules are non-negotiable. If you find yourself about to violate one, stop and rewrite. The rules exist because they are the difference between a presentation that feels alive and one that feels like a template.

---

## Rule 1 — Hero's-journey arc, not a list

Every presentation is a **narrative of discovery**, not a bullet-pointed method section. The audience should feel they are watching someone solve a puzzle in real time.

**Canonical structure:**
1. A setup — the question the field hasn't answered
2. A first attempt — the obvious approach
3. A crisis — the first attempt fails in a specific, teachable way
4. A pivot — a new insight changes the direction
5. Sometimes a second crisis — the pivot works partially, revealing a deeper problem
6. The breakthrough — the method that finally cracks it
7. Validation — evidence the breakthrough actually works
8. Contributions and honest limits

The paper-2 exemplar has **two crises and one breakthrough**. That's the gold standard shape when you can find it in the source material. If the source has only one crisis, that's fine — but there must be at least one. A presentation without a pivot is just a report.

**What this rules out:**
- "Methods → Results → Discussion" ordering (that's a manuscript, not a talk)
- "Topic 1, Topic 2, Topic 3" ordering (no tension, no payoff)
- "Here's everything we did" laundry lists (no selection pressure, no takeaway)

**In the interview, if the user can't identify a crisis or pivot, ask:** *"What was the first thing that didn't work? Why didn't it work? What did you try next?"* Almost every real research project has a pivot — it just isn't in the manuscript version. Dig it out.

---

## Rule 2 — Audience bridge

Never start where the presenter is. Start where the audience is.

At the top of Round A in the interview you ask what the audience already knows. That answer is load-bearing — it determines the **second section** of the presentation (after the title). The second section is always **"Why your existing tool breaks on this problem"** — framed against the audience's known toolkit.

- Audience knows bag-of-words → Section 3 is "Why bag-of-words breaks here"
- Audience knows OLS regression → Section 3 is "Why OLS breaks here"
- Audience knows survey measurement → Section 3 is "Why surveys can't capture this"
- Audience is specialists → Section 3 is "Why the canonical method in our subfield breaks here"

From there, **every subsequent concept is introduced as an extension or repair of a concept they already understand.** A sentence transformer is "bag-of-words but for meaning." SetFit is "prototype matching that learns the distinction instead of matching against static reference points." Contrastive learning is "teaching by examples, not definitions." Always a bridge, never a cliff.

**What this rules out:**
- Opening with a framework diagram the audience has never seen
- Using jargon in the first three sections
- Assuming the audience has read the theoretical anchors (they haven't)

---

## Rule 3 — "Land this" sentences

Every section has exactly one sentence the speaker **must** say out loud. It lives in bold in the speaker notes under the heading **"Land this."** It is the one thing the audience will remember from that section if they remember nothing else.

Rules for "Land this" sentences:
- **One sentence only.** Two is cheating.
- **Complete thought, not a fragment.** "The grain-size lesson" is not a Land This. "For narrative constructs, the unit of analysis is not a default — it's a theoretical decision" is.
- **Can be said aloud in 10 seconds.** If it takes longer, cut it.
- **Contains the payoff,** not the setup. "We pivoted to passage-level" is the fact. "Sentence-level coding will always under-count accumulating narrative constructs" is the payoff.
- **Never a question.** Land-this sentences are claims.

In the presentation's Section 12 (Contributions), there is also **one overall "one-sentence takeaway"** — the single sentence the audience should carry home from the whole talk. Treat it with extra care.

---

## Rule 4 — Honest limitations

Every presentation has a section where weaknesses are surfaced, not buried. This is non-negotiable for three reasons:

1. **Scientific integrity** — the user is a working scientist in a Popperian tradition (see their `CLAUDE.md`). Hiding weaknesses violates their values.
2. **Credibility** — audiences trust speakers who volunteer their limits. Volunteering a limit disarms the reviewer who was about to ask about it.
3. **Future-proofing** — if the user presents the same work next year and the limit has been addressed, they can say "we've now fixed X" and have a payoff.

**Where limitations go:**
- **In Section 12 of `index.html`** — always a dedicated paragraph, never a single line
- **In the speaker notes for Section 12** — with language the user can actually say aloud without flinching
- **In `references.md`** — any unverified citations flagged as such

**What counts as a limitation:**
- Known measurement weaknesses (low CI agreement, ceiling effects)
- Sample-size issues
- Validation circularity (LLM used for prototypes AND scoring)
- Fragile downstream results
- Unverified citations or missing page numbers
- Deferred robustness checks

**What does NOT count as a limitation:**
- "We didn't have time." Everybody didn't have time. That's not a limit, it's an excuse.
- "Data was messy." The audience knows data is messy. Be specific.

---

## Rule 5 — Four companion files, always

Every build produces:
1. `index.html` — the presentation itself
2. `speaker_notes.md` — the script the speaker uses during the talk
3. `glossary.md` — every technical term in plain English
4. `references.md` — APA 7 citation list with verification notes
5. `README.md` — how to open, prepare, and fall back

This is five files, counting the README. The "four companion files" are docs 2–5. Always produce all of them. Express mode does not skip any of them — it only collapses the interview.

**Why all four, always:**
- `speaker_notes.md` is the user's safety net during the live talk
- `glossary.md` is the user's morning-of re-onboarding
- `references.md` is what the user submits with their handout
- `README.md` is what survives six months from now when the user forgets how to open the file

If the user explicitly declines one of these in the interview, ask twice and log the decision. Do not quietly drop any.

---

## Rule 6 — Real numbers when possible

If the user has an empirical project, the charts in the presentation should use **real numbers from the project's output files**, not mocked-up plausible-looking values.

**How:**
- During Phase 1 source discovery, note where numeric outputs live (JSON, CSV, pickle files)
- During the build, read those files directly and extract the numbers that populate the Chart.js config blocks
- Never fudge. If a number looks ugly, show it ugly. Ugly numbers are more credible than round ones.

**When mock is OK:**
- The user chose "illustrative" in the interview
- The real numbers aren't available yet (pilot only, full run pending)
- The chart is conceptual (e.g., the embedding-space sketch in Section 4 of paper-2 is a visual metaphor, not a real UMAP)

**When mock is used, mark it:**
- Inline HTML comment near the Chart.js config
- Note in `README.md` under "Known limitations"

---

## Rule 7 — Citations verified

Never invent a citation. This is the hardest rule because the temptation is to pad the references section to look comprehensive.

**Process:**
1. Every citation in `index.html` appears as a hoverable badge with a unique code (RM21, T22, etc.)
2. Every badge has a corresponding entry in `references.md`
3. Before including a citation, verify it in one of three ways:
   - You can see the PDF in the user's project folder (e.g., `Rindova's Papers/`)
   - It is a widely-known canonical work that would be uncontroversial to any reader (Sentence-BERT, BERT, FinBERT, Loughran-McDonald)
   - The user provided the citation directly in the interview
4. If none of the three apply, you still may include the citation BUT tag it `[UNVERIFIED]` in `references.md` and tell the user in the final report.

**Never make up:**
- Author names
- Journal names
- Page numbers
- DOIs (the user will check them)
- Volume/issue numbers

If uncertain, write "Advance online publication" for journals or "(Working paper)" for unpublished work.

---

## Rule 8 — Offline-safe

The user presents in classrooms that may have flaky wifi. The HTML must work without internet.

**Default behavior (CDN mode):**
- Chart.js and Anime.js load from `cdn.jsdelivr.net`
- Once loaded, browsers cache them; subsequent opens work offline
- README explains this and warns the user to open the file once with internet before the talk

**Offline mode (user opts in):**
- Download Chart.js and Anime.js into `assets/` via `curl`
- Rewrite the `<script src="...">` tags in `index.html` to point at the local files
- Verify the files exist on disk before reporting success
- README updated to say "this build is fully offline"

**Never depend on:**
- Fonts that require live loading (Google Fonts is OK because it degrades gracefully to system fonts)
- Background API calls
- Remote images (embed as SVG or base64 if needed)

---

## Applying the rules during the interview

You don't quote the rules to the user. You *enforce* them silently. The interview questions are designed so the answers automatically feed the rules:

- The "audience prior knowledge" question → Rule 2 (bridge)
- The "hero's journey arc" question → Rule 1 (narrative)
- The "honest limitations" question → Rule 4
- The "figures: real or mock" question → Rule 6
- The "offline mode" question → Rule 8

If the user's answers are incomplete, **you** fill in the gaps using the rules. If the user refuses a rule (e.g., "I don't want to mention any limitations"), gently push back once — explain briefly why it matters — then respect their choice and log it.

---

## One more thing: the tone

The presentation register is **academic conversational**, not corporate and not TED. That means:

- Use "we" and "I" freely
- Em-dashes are encouraged
- Humour is OK in small doses (one wry aside per presentation, no more)
- Never say "unlock" as a verb
- Never say "leverage" as a verb
- Avoid exclamation marks
- Avoid rhetorical questions in section titles
- Use real words: "because," "so that," "even though"
- Italicise *theoretical constructs* on first mention

The paper-2 exemplar is your reference for tone. If in doubt, re-read a few sections of that `index.html` and match the register.
