# HTML Template Reference

This file documents the structural scaffolding for `index.html`. When building a new presentation, adapt this skeleton — don't copy it literally. Every section MUST have the structural elements listed. Colors, content, and chart data change per build; structure does not.

---

## File organization

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <!-- meta, title, fonts, CDN scripts, inline <style> -->
</head>
<body>
  <div class="progress" id="progress"></div>
  <nav class="navdots" id="navdots"></nav>

  <section id="s1">...</section>   <!-- Title -->
  <section id="s2">...</section>   <!-- Big Question -->
  <section id="s3">...</section>   <!-- Audience Bridge -->
  <section id="s4">...</section>   <!-- Core Tool / Concept -->
  <section id="s5">...</section>   <!-- Constructs / Framework -->
  <section id="s6">...</section>   <!-- Data / Source -->
  <section id="s7">...</section>   <!-- Crisis 1 -->
  <section id="s8">...</section>   <!-- First Working Approach -->
  <section id="s9">...</section>   <!-- Crisis 2 (optional) -->
  <section id="s10">...</section>  <!-- Breakthrough -->
  <section id="s11">...</section>  <!-- Validation -->
  <section id="s12">...</section>  <!-- Contributions + Limitations -->
  <section id="refs">...</section> <!-- References -->

  <script>
    <!-- nav dots, progress bar, reveal observer, roadmap SVG,
         embed canvas animation, Chart.js configs, key handlers -->
  </script>
</body>
</html>
```

Single file. No build step. All CSS inline in `<head>`. All JS inline at bottom of `<body>`.

---

## Required head elements

```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>[PRESENTATION TITLE] — Paper [N] Journey</title>

<!-- Google Fonts: Fraunces (display serif), Inter (sans), JetBrains Mono (code) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:wght@400;600;800&family=Inter:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">

<!-- Chart.js for all data visualizations -->
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>

<!-- Anime.js for path / roadmap animations -->
<script src="https://cdn.jsdelivr.net/npm/animejs@3.2.1/lib/anime.min.js"></script>
```

If offline mode is requested, replace the CDN `<script src>` lines with `assets/chart.min.js` and `assets/anime.min.js` after downloading.

---

## CSS variables (palette options)

Every build declares these variables at the top of `<style>`. Change values based on the user's palette choice.

### Cream academic (default, the paper-2 palette)
```css
:root {
  --cream: #faf7f2;
  --cream-2: #f3efe6;
  --ink: #0f1e3d;
  --ink-2: #2a3758;
  --muted: #6b7791;
  --pi: #2d9e94;       /* teal — first construct / positive */
  --ci: #e94e4e;       /* coral — second construct / tension */
  --n:  #9aa3b5;       /* grey — baseline */
  --mi: #c58b2f;       /* ochre — optional third accent */
  --line: #dcd6ca;
  --highlight: #fff6d8;
}
```

### Dark academic
```css
:root {
  --cream: #0d1628;
  --cream-2: #172139;
  --ink: #f5f0e6;
  --ink-2: #c8c3b5;
  --muted: #7f8aa1;
  --pi: #4ab8ad;
  --ci: #ff7b7b;
  --n:  #6b7591;
  --mi: #e3b061;
  --line: #2a3551;
  --highlight: #3d4a6e;
}
```

### Minimal monochrome
```css
:root {
  --cream: #ffffff;
  --cream-2: #f5f5f5;
  --ink: #000000;
  --ink-2: #333333;
  --muted: #777777;
  --pi: #1a1a1a;
  --ci: #b81e1e;
  --n:  #999999;
  --mi: #1a1a1a;
  --line: #e0e0e0;
  --highlight: #fffbcc;
}
```

---

## Fixed CSS blocks (reuse verbatim, adapt colors via variables)

Every build reuses these CSS blocks with minimal changes:

1. **Base reset + typography** — `* { box-sizing }`, body font, h1-h3 fonts
2. **`.navdots`** — fixed right-side navigation dots with tooltips
3. **`.progress`** — top scroll progress bar
4. **`section`** — min-height 100vh, padding 90px 8vw 80px
5. **`.section-num` / `.section-title` / `.section-kicker`** — the heading trio
6. **`.reveal`** — opacity/translate transition, `.in` class flips it on
7. **`.cite`** — citation badge with `data-full` hover tooltip
8. **`.takeaway`** — dark callout for the "land this" sentence
9. **`.banner.crisis` / `.banner.breakthrough`** — section status pills
10. **`.chart-wrap`** — white card around every Chart.js canvas
11. **`.stat-box`** — number + label cards
12. **`.confmat`** — confusion matrix table styling
13. **`.timeline`** — vertical roadmap with pulsing current marker
14. **`@media print`** — page breaks per section
15. **`@media (max-width: 720px)`** — mobile fallback

See the paper-2 `index.html` for the full, tested CSS. Copy-paste it as your starting point and adjust only the color variables.

---

## Required structural elements per section

**Every section must include:**

```html
<section id="sN">
  <div class="section-num reveal">Stop NN · [Category]</div>   <!-- section header -->
  <h2 class="section-title reveal reveal-delay-1">[TITLE]</h2>
  <p class="section-kicker reveal reveal-delay-2">[ONE-LINE HOOK]</p>

  <!-- body content: body-text paragraphs, visuals, etc. -->

  <div class="takeaway reveal">
    <h4>[LABEL LIKE "LAND THIS"]</h4>
    <p>[THE LAND-THIS SENTENCE]</p>
  </div>
</section>
```

Sections marking a crisis or breakthrough also include a banner pill:

```html
<span class="banner crisis reveal">Failure Mode</span>
<!-- OR -->
<span class="banner breakthrough reveal">Methodological Pivot</span>
```

---

## Section-by-section content template

### Section 1 — Title
- Hero title with two colored emphasis spans (`.em-pi`, `.em-ci`)
- One-sentence subtitle that previews the journey
- Meta strip: course, program, focal theory, data (each with tiny uppercase label)
- Animated SVG roadmap showing 12 stops (see JS block below)

### Section 2 — The Big Question
- Opening prose paragraph introducing the theoretical problem
- Oversized serif blockquote (the `.quote-big` class) — one pivotal quote, real or paraphrased, with `quote-source`
- Follow-up paragraph framing why measurement is hard
- `.takeaway` card: "The question this paper answers"

### Section 3 — Audience Bridge
- Kicker reminds audience what they know
- Two-card `.bow-compare` grid: LEFT = what their existing tool sees (with example sentences + word bags), RIGHT = what we actually need
- Closing paragraph naming the leap (e.g., "symbolic → distributional semantic") with citation badges

### Section 4 — Core Tool / Concept
- Explainer prose
- Visual diagram — usually a `<canvas>` element with a hand-drawn illustration OR a single Chart.js chart
- `.takeaway` with a mental model the audience can picture

For the paper-2 exemplar, Section 4 uses a custom 2-D canvas showing three clusters of points labeled PI, CI, N — animated to draw in on IntersectionObserver entry. See the JS template.

### Section 5 — Constructs / Framework
- Kicker introducing the theoretical taxonomy
- Three `.construct-card` cards in a responsive grid, each with:
  - Tiny uppercase label ("Dimension One")
  - Construct name as h3
  - 2-sentence definition
  - Monospace example passage
- Closing paragraph introducing optional cross-cutting flag (if applicable)

### Section 6 — Data
- Kicker with the data source name
- Four `.stat-box` cards with the key numbers (sample size, venues, sectors, time period)
- Paragraphs describing sampling strategy and validation-by-design choices

### Section 7 — Crisis 1
- `crisis` banner
- Prose describing the first approach
- `.chart-wrap` with a Chart.js bar chart showing the failure mode (e.g., "sentence-level results")
- Insight paragraph explaining what went wrong
- Second `.chart-wrap` showing the after-pivot numbers if space allows
- `.takeaway`: the lesson

### Section 8 — First Working Approach
- Numbered steps (5 is a good number — 3 too thin, 7 too many) as short body-text paragraphs
- `.takeaway`: "Why this design?"

### Section 9 — Crisis 2 (OPTIONAL — include if the user had two crises)
- `crisis` banner
- Two-column `.confmat-wrap`: LEFT = confusion matrix table showing where the model failed, RIGHT = explanatory prose
- `.takeaway`: the ceiling of the method

### Section 10 — Breakthrough
- `breakthrough` banner
- Intuition paragraph introducing the new method
- Two `.pair` cards (positive + negative) showing concrete example pairs
- Method details paragraph
- Before/after: `.confmat-wrap` with new confusion matrix on left, Chart.js method-comparison bar on right
- `.takeaway`: "What changed"

### Section 11 — Validation
- Discriminant validity paragraph + `.chart-wrap` with correlations vs alternative measures
- Venue / construct-validity paragraph + `.chart-wrap` with cross-group comparison
- (Optional) third validity check

### Section 12 — Contributions, Limitations & Road Ahead
- Contributions paragraph (1–2 sentences, no more)
- "What this enables" paragraph (future uses)
- `.timeline` with done/current/next milestones
- **Honest limitations paragraph** — non-negotiable per Rule 4
- `.takeaway`: the one-sentence overall takeaway

### References Section
- `id="refs"`, `background: var(--cream-2)` for visual separation
- Ordered list with `.refs-list` class
- APA 7 format, italicized journal names via `<em>`
- Verification note at the bottom if any citations are flagged

---

## Required JavaScript blocks

### 1. Nav dots + progress bar
```js
const sections = document.querySelectorAll('section');
const navdots = document.getElementById('navdots');
const labels = ['Title', 'Question', ...]; // one per section
sections.forEach((s, i) => {
  const dot = document.createElement('button');
  dot.className = 'navdot';
  dot.setAttribute('data-label', labels[i] || '');
  dot.addEventListener('click', () => s.scrollIntoView({behavior: 'smooth'}));
  navdots.appendChild(dot);
});
window.addEventListener('scroll', () => {
  const docH = document.documentElement.scrollHeight - window.innerHeight;
  document.getElementById('progress').style.width = ((window.scrollY / docH) * 100) + '%';
  // update active dot based on scroll position
});
```

### 2. Reveal-on-scroll
```js
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) e.target.classList.add('in');
  });
}, { threshold: 0.12 });
document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));
```

### 3. Roadmap SVG animation
Path element in `<svg>` that gets its dasharray/dashoffset animated on load. N dots placed along the path via `getPointAtLength(len * (i + 0.5) / N)`. Dots fade in sequentially.

### 4. Custom canvas animations (e.g., embedding space)
Canvas element with a progress variable driven by `requestAnimationFrame` inside an IntersectionObserver. Draws clusters as translucent circles, then point dots, then labels. Keep it ≤50 lines.

### 5. Chart.js helper
```js
Chart.defaults.font.family = 'Inter, sans-serif';
Chart.defaults.color = '[--ink-2 hex value]';

function makeChartWhenVisible(canvasId, configFn) {
  const el = document.getElementById(canvasId);
  if (!el) return;
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting && !el.dataset.done) {
        el.dataset.done = '1';
        new Chart(el.getContext('2d'), configFn());
        obs.disconnect();
      }
    });
  }, { threshold: 0.3 });
  obs.observe(el);
}
```
Every chart uses `makeChartWhenVisible` so animations fire when the section scrolls into view, not on page load.

### 6. Keyboard handlers
```js
document.addEventListener('keydown', (e) => {
  if (e.key === 'ArrowDown' || e.key === 'PageDown') { /* scroll to next section */ }
  if (e.key === 'ArrowUp' || e.key === 'PageUp') { /* scroll to prev section */ }
});
```

---

## Chart types by use case

| Use case | Chart type | Notes |
|----------|-----------|-------|
| Category proportions across groups (e.g., PI/CI/N by venue) | Stacked bar, 100% height | `stacked: true`, y-axis max 100 |
| Before/after method comparison | Horizontal bar | `indexAxis: 'y'` |
| Discriminant validity correlations | Grouped bar | Two datasets, low y-max (~0.4) |
| Venue / group comparison of means | Grouped bar (not stacked) | Normal orientation |
| Single-metric trend | Line | Only if time-series |
| Confusion matrix | HTML `<table>`, NOT Chart.js | `.diag` class for diagonals, `.err` for errors |

**Animation durations:** 1200–1400 ms for bars, 1500 ms for custom canvas, 1800 ms for roadmap path draw-on. Never auto-loop.

---

## Citation badge pattern

```html
This leap from symbolic to distributional semantic text analysis
<span class="cite" data-full="Grimmer, J., & Stewart, B. M. (2013). Text as data: The promise and pitfalls of automatic content analysis methods for political texts. Political Analysis, 21(3), 267–297.">GS13</span>
was formalized by...
```

The `data-full` attribute is the tooltip content. CSS `.cite:hover::after` renders it as a dark floating tooltip above the badge. Use a short code (author initials + year) as the visible text.

Reuse the same code if a citation appears multiple times in the HTML.

---

## Responsive + print rules

```css
@media (max-width: 720px) {
  .navdots { right: 12px; }
  section { padding: 70px 6vw; }
  .bow-compare, .confmat-wrap, .contrast-demo { grid-template-columns: 1fr; }
}

@media print {
  .navdots, .progress { display: none; }
  section { min-height: auto; page-break-after: always; }
}
```

The print rule lets the user generate a PDF backup via Ctrl+P → "Save as PDF" directly from the browser.

---

## One hard constraint

The total `index.html` should be **50–80 KB** for a 12-section build. If you find yourself over 100 KB, you've added too much inline content — trim. If under 40 KB, you've skimped — re-read the user's content answers and add depth.

Paper-2 exemplar is ~60 KB. That's the target.
