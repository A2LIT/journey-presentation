# Gold-Standard Exemplar — Paper 2: Measuring Futurescapes

This is the reference build. When deciding how much depth, how many sections, how rich the speaker notes, or how thorough the glossary, point at this build and match it.

---

## Location

`<your-projects-root>/earnings-call-research/paper-2-measurement/presentation/` (private — replace with your own exemplar path)

Files:
- `index.html` (~60 KB, 12 content sections + references)
- `speaker_notes.md` (~21 KB, per-section scripts + pacing table)
- `glossary.md` (~8 KB, 40+ terms)
- `references.md` (~4 KB, 14 APA 7 citations + verification notes)
- `README.md` (~5 KB, setup + morning-of checklist + emergency fallback)

---

## Why this is the exemplar

- **Two crises, one breakthrough** — sentence-level grain-size failure, then centroid PI/CI discrimination failure, then SetFit contrastive fine-tuning as the resolution. Canonical journey shape.
- **Audience bridge** — the user's audience knew bag-of-words only. Section 3 is literally "Why bag-of-words breaks here," with side-by-side examples showing negation and synonymy failures. Bridge executed cleanly.
- **Real numbers** — every chart number comes from the actual project output files (dominant agreement %, Pearson r, false-positive rates, venue differences). No mocks.
- **Honest limitations** — CI Pearson r of 0.61 is surfaced in Section 12, not buried. LLM-validation circularity is named. Regression fragility under the S&P 500 market proxy is named.
- **Verified citations** — 14 citations, all either from the user's `Rindova's Papers/` folder or canonical works. Two flagged for final verification (Rindova & Martins 2024 pages, Campion & Campion 2025 publication status).
- **Offline-capable** — CDN by default, with documented curl commands for full offline mode in `README.md`.

---

## When to deviate from this exemplar

- **Shorter talks (10–15 min):** drop to 8 sections. Merge Constructs + Data, drop Crisis 2 if the project only had one pivot, shorten Validation to one chart.
- **Conceptual papers (no empirical data):** replace Data/Crisis/Validation sections with Literature, Argument Development, Counterargument, Synthesis. Keep the journey shape.
- **Longer talks (45–60 min):** expand the Validation section with 2–3 extra charts and add a full "Extensions / Future Work" section between 12 and References.
- **Specialist audience:** drop the audience-bridge Section 3 entirely — replace with a methodological-positioning section that locates this work relative to the canonical methods of the subfield.

---

## What not to import from this exemplar

- **The specific palette.** Cream/navy/teal/coral is the paper-2 palette. A different topic may call for a different palette — ask the user.
- **The 30-minute pacing.** That was tuned for this specific talk. Re-derive pacing from the user's duration answer.
- **The citation list.** Every presentation has its own citations. Never copy-paste this list into another build.
- **The phrasing of "land this" sentences.** These are content-specific. Rewrite per build.

---

## Reading the exemplar before a new build

If you are about to build a new journey presentation, read the paper-2 `index.html` first (it is your reference for CSS patterns, JS block structure, and tone). Then read its `speaker_notes.md` to calibrate how rich the per-section blocks should be. Then start Phase 0 of the new interview.

You do not need to read `glossary.md` or `references.md` of the exemplar — their content is topic-specific. The structure is documented in `html_template.md` and `design_philosophy.md` of this skill folder; that's enough.
