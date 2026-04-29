# journey-presentation

A Claude Code skill that builds **journey-based scroll infographic presentations** from a research project or topic brief. Designed for doctoral seminars, conference talks, and capstone briefings.

The skill runs an interactive interview (full ~10 min, or express ~2 min), scans your source material, confirms a 12-section outline, then produces a self-contained `presentation/` folder you can open in any browser.

## What it produces

```
presentation/
├── index.html         # single-file scroll infographic (animations + Chart.js)
├── speaker_notes.md   # per-section script + pacing table
├── glossary.md        # 40+ terms defined for the audience
├── references.md      # APA 7 citations with verification notes
└── README.md          # setup, morning-of checklist, emergency fallback
```

## Install

Clone this repo into your Claude Code skills directory:

**macOS / Linux:**
```bash
git clone https://github.com/A2LIT/journey-presentation.git ~/.claude/skills/journey-presentation
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/A2LIT/journey-presentation.git $env:USERPROFILE\.claude\skills\journey-presentation
```

Restart Claude Code. The skill will autoload.

## Use

In any Claude Code session, trigger it with:

- `/journey-presentation`
- or "build a journey presentation"
- or "scroll infographic presentation"
- or "doctoral seminar slides"

Claude will greet you, ask for `full` or `express` mode, then walk through source discovery, a structured interview, outline confirmation, and the build.

## Files in this skill

| File | Purpose |
|---|---|
| `SKILL.md` | The skill's entry point and process script |
| `design_philosophy.md` | Eight non-negotiable style rules for every output |
| `html_template.md` | Reference HTML skeleton with sections, animations, Chart.js, palette |
| `questions.md` | Interview question bank with tuned option phrasings |
| `examples/paper2_reference.md` | Notes on the gold-standard exemplar build |

## License

MIT — see [LICENSE](LICENSE).
