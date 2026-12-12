# GSAP Motion Design Exercise Series
### Interaction Design

**Live site: [wonjyou.github.io/gsap-lesson](https://wonjyou.github.io/gsap-lesson/)**

[![The exercise series index page, listing the foundation exercises](docs/screenshot.png)](https://wonjyou.github.io/gsap-lesson/)

A self-contained curriculum of 10 progressive exercises teaching GSAP.js for web motion design. Each file is a standalone HTML document — no build tools, no dependencies, no setup required.

---

## How to Use

Browse the exercises online at https://wonjyou.github.io/gsap-lesson/ (GitHub Pages, served from `main`), or run them locally:

1. Download or clone this folder
2. Open `index.html` in a browser for the course navigation page
3. Work through exercises in order — each builds on the previous
4. Open any individual `.html` file directly to jump to a specific topic

No local server is needed. All files run directly from the filesystem.

---

## Exercise Overview

### Foundations

| # | Title | Key Concepts |
|---|-------|-------------|
| 01 | Basic Tweens | `gsap.to()`, `gsap.from()`, `gsap.fromTo()` |
| 02 | Duration, Delay & Ease | `duration`, `delay`, easing curves (`power2`, `elastic`, `bounce`, `back`) |
| 03 | Transform Properties | `x`, `y`, `scale`, `rotation`, `opacity` |
| 04 | Stagger Animations | `stagger`, `from`, `grid: "auto"`, 2D grid stagger |
| 05 | Timelines | `gsap.timeline()`, position parameter, `play()`, `pause()`, `reverse()` |

### Intermediate

| # | Title | Key Concepts |
|---|-------|-------------|
| 06 | Complex Sequencing | `defaults`, `labels`, `repeat`, `yoyo`, lifecycle callbacks |
| 07 | ScrollTrigger Basics | `trigger`, `start`/`end`, `toggleActions`, animating plain objects |
| 08 | Pinning & Scrubbing | `scrub`, `pin`, scroll-driven animation, page progress bar |

### Advanced

| # | Title | Key Concepts |
|---|-------|-------------|
| 09 | Text Reveals & Parallax | Overflow mask reveals, character splitting, multi-layer parallax |
| 10 | Interaction & Combined | Custom cursor, hover timelines, magnetic button, `gsap.quickTo()` |

---

## Structure of Each Exercise

Every file includes:

- **Title and exercise number**
- **Learning Objective** — what the student will understand by the end
- **Concept Explanation** — a short callout explaining the "why" not just the "how"
- **Working Demo** — interactive, button-triggered or scroll-driven examples
- **Inline Code Hints** — annotated code shown alongside each demo
- **Challenge Extension** — an optional assignment to push further

---

## Dependencies

All loaded via CDN — no installation needed.

```
GSAP 3.12.5       https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/gsap.min.js
ScrollTrigger     https://cdn.jsdelivr.net/npm/gsap@3.12.5/dist/ScrollTrigger.min.js
```

ScrollTrigger is only loaded in exercises 07–10 where it is used.

---

## Design Constraints

- Minimal black and white aesthetic
- `'Courier New', monospace` throughout
- No CSS frameworks
- No JavaScript frameworks
- No bundlers or build steps
- All layout done with CSS Grid and Flexbox

---

## Concepts Covered

```
gsap.to / gsap.from / gsap.fromTo
duration / delay / ease
x / y / scale / rotation / opacity / scaleX / scaleY
stagger (linear, from, grid)
gsap.timeline()
  position parameter ("-=", "+=", absolute, labels)
  defaults / repeat / yoyo
  play / pause / reverse / restart / progress / seek
  onStart / onComplete / onUpdate / onRepeat callbacks
ScrollTrigger
  trigger / start / end / markers
  toggleActions
  scrub / pin / pinSpacing
Overflow mask text reveal
Character-level text splitting
Multi-layer parallax
Custom cursor with gsap.quickTo()
Hover timelines (play / reverse pattern)
Accordion toggle (timeline as state machine)
Magnetic button effect
```

---

## Suggested Class Schedule

| Week | Exercises | Topic |
|------|-----------|-------|
| 1 | 01, 02, 03 | GSAP fundamentals and transform properties |
| 2 | 04, 05 | Stagger and timelines |
| 3 | 06 | Complex sequencing and choreography |
| 4 | 07, 08 | ScrollTrigger, pinning, and scrubbing |
| 5 | 09, 10 | Advanced techniques and combining everything |

---

## Notes for Instructors

- Exercises 07–10 require scrolling — use a full browser window, not a small preview pane
- Exercise 08 uses `position: sticky` internally for parallax — this requires content tall enough to scroll
- Exercise 10's custom cursor hides the default system cursor (`cursor: none`) — this is intentional
- The `markers: true` option is commented out in ScrollTrigger exercises; uncommenting it shows the debug start/end lines directly in the browser — useful for live demonstration
- Character splitting in Exercise 09 is done manually (without the Club GSAP SplitText plugin) so students understand the underlying technique before using abstractions

---

*GSAP is a product of GreenSock. Free for most uses — see [gsap.com/licensing](https://gsap.com/licensing/) for details.*
