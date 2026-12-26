# Datasheet redesign — visual identity

**Date:** 2026-12-26
**Status:** approved to proceed (Palash: "take a judgement call and move with it")

## Intent and why

The portfolio's content is strong and specific — seven case studies with real
tradeoffs, a vendor portfolio, a leadership section. The *theme* is not. A
side-by-side fetch of srivastavapalash.com and an unrelated portfolio
(lakshyasri.github.io) found the same skeleton and, in places, the same literal
strings: `Explore my work ↗` on both, `0N / LABEL` section numbering on both,
`I'm X —` hero intros, parallel "built to last" footers.

The visual tokens confirm it. `--bg: #0f1318`, Space Grotesk + DM Sans + IBM
Plex Mono, `--accent: #93c5fd`, 37 `border-radius` declarations, pill buttons,
a ⌘K palette. That stack *is* the house style of AI-generated developer
portfolios. A reader who has seen three of them recognises it in two seconds,
and the recognition discredits the content underneath it.

So: keep the content and structure, replace the identity.

## Goals

- A visual system no generator produces by default.
- The look should *mean* something for this particular person — infrastructure
  work presented as engineering documentation.
- Survive a long read. The case studies are the reason to stay on the page.
- Keep all existing behaviour and tests green (10 browser, 5 unit, axe clean).

## Non-goals

- No content rewrite. Copy changes only where the old theme's phrasing is
  itself a tell.
- No new framework, build step or dependency. The site stays buildless.
- No restructuring of sections or case studies.

## Anti-goals

- **A costume.** If the datasheet conceit reads as a gimmick by the third
  scroll, it has failed in the same way the ⌘K terminal fails — charming once,
  tiring after. The device must earn its place, not decorate.
- Trading legibility for theme. Graph paper behind body copy is a mistake.
- Losing the accessibility baseline. Contrast must stay AA or better.

## Approaches considered

Four visual directions were mocked as heroes and shown in the browser
companion:

| | Direction | Trade-off |
|---|---|---|
| A | **Editorial** — warm paper, serif display, rust accent, footnote labels | Biggest departure, most "a person wrote this". But a magazine look says nothing about infrastructure; the fit is generic. |
| B | **Datasheet** — graph stock, hairline rules, tables, sheet numbers, revision marks | Literal fit for platform work. Risk: curdles into a gimmick if applied at full strength everywhere. |
| C | **Swiss poster** — white/black/hot orange, type large enough to be the layout | Loudest and most memorable. But art-directed loudness fights seven long case studies. |
| D | **Current** (control) — dark navy, Space Grotesk, pale blue, ⌘K pills | The thing being escaped. |

**Palash picked B.** A follow-up screen offered three dial settings within B:
B1 restrained (no graph paper, no borders), B2 standard (graph field, bordered
sheets, orange), B3 blueprint (the system inverted onto cyanotype blue).

**Chosen: B1 as the base, B2 moves reserved for the case studies.** My call,
handed to me explicitly. Reasoning: full graph paper on every screen is loud and
makes sustained reading tiring, which attacks the one thing the site needs
(people finishing the case studies). Flat stock and hairline tables everywhere;
the bordered sheet, the sheet number and the orange appear only where "this is a
document" buys something. B3 was dropped because blue-on-dark walks straight
back to the tell being removed.

## The design

### Palette

Light, warm, flat. No gradients, no glow, no elevation.

| Token | Value | Use |
|---|---|---|
| `--bg` | `#f4f3f0` | page stock |
| `--surface` | `#faf9f6` | sheets, raised blocks |
| `--ink` | `#14161a` | primary text, rules, inverted bars |
| `--muted` | `#5e5b55` | secondary text |
| `--dim` | `#86827a` | labels, table keys |
| `--line` | `#d6d3cc` | hairlines |
| `--accent` | `#c23c06` | one accent, used sparingly |
| `--grid` | `#e4e2dc` | graph field (case-study sheets only) |

`--accent` is darkened from the mockup's `#d4440a` to hold AA contrast on
`--surface`. Verify with axe; darken further if it fails.

### Type

- **Display and structural:** IBM Plex Mono (already self-hosted, 400/500).
  Headlines, labels, tables, nav, figures.
- **Body:** DM Sans (already self-hosted). Case-study prose and paragraphs only.
- **Space Grotesk is removed.** It is the single loudest tell in the stack. The
  font file stays on disk but is unreferenced; deleting it is a later cleanup.

Reading the font files as a pairing: Plex Sans would be the authentic partner to
Plex Mono, but it would mean adding a woff2. DM Sans is neutral enough and
already paid for. My call; revisit if the pairing looks wrong in situ.

### Form rules

- `border-radius: 0` everywhere. No exceptions.
- No `box-shadow`, no `backdrop-filter`, no `blur()`, no gradients.
- Borders are hairlines (`1px solid var(--line)`) or structural (`1.5px solid
  var(--ink)`).
- Numbers live in two-column tables with a hairline above each row — key in
  `--dim`, value right-aligned in `--ink`. This replaces every stat card,
  counter and meter.
- Buttons are rectangles: filled `--ink` for primary, `1.5px` outlined for
  secondary.

### Section treatments

- **Nav** — a sheet header: monogram in a box at left, uppercase mono links at
  right, a rule beneath. Flat, not sticky-blurred.
- **Hero** — the title sheet. Left column: `SUBJECT —` label, display headline,
  one sans paragraph, two rectangular CTAs. Right column: `SPECIFICATIONS —`
  and the stat table. A `REV 04 — 2026` mark in the header strip.
- **Case studies** — this is where B2 lives. Each becomes a bordered sheet with
  an inverted header bar reading `SHEET 0N / 07 — <DISCIPLINE>`, a faint graph
  field behind the figure column only, the headline and prose at left, and the
  diagram as `FIG. N.1` with its own table beneath. Engineering notes stay as
  the existing accordion, relabelled `[ + ] ENGINEERING NOTES`.
- **About / leadership / experience / toolkit / education / contact** — B1
  throughout: flat stock, hairline rules, mono labels, tables for anything
  numeric. The experience timeline becomes a ruled register rather than a
  decorated timeline.
- **Overlays** — the terminal and ⌘K palette are kept (they work, and they are
  his) but restyled onto the paper palette and reframed as an index rather than
  a glowing console. The palette's framing copy moves away from command-palette
  cliché.

### What's left to the builder

- Exact spacing scale and type ramp, within the rules above.
- Which one-off illustration hexes in the diagram marks need remapping versus
  leaving alone.
- Whether the graph field reads better at 19px or 24px pitch.
- Dark-mode handling: the site is currently dark-only, so going light inverts
  the default. If a `prefers-color-scheme` branch is wanted later, B3 blueprint
  is the natural dark counterpart — out of scope now.

## Verification

- `npm test` (5 unit) and `npm run test:browser` (10 browser + axe) stay green.
- Screenshot the full page at desktop and mobile widths and read it end to end
  before calling it done.

---

## Addendum — genre recon (2026-12-26)

Palash asked what else exists in this field, and supplied the current résumé
(`~/Downloads/Palash_Srivastava.pdf`). Two findings worth recording.

### 1. There is no genre to be different from — which is the opportunity

Searching for SRE / platform / AIOps portfolios returns almost nothing designed.
The results are LinkedIn profiles, homelab READMEs, and a handful of GitHub
Pages sites (`franklindot04.github.io`, `alanliangdev.github.io`,
`katatnt.github.io`) that are all the same dark-mono template. One of them is
literally titled **"kata@portfolio:~ — boot.log"** — the same terminal-boot
device this site already has in `boot.js`. The signature gimmick is someone
else's title tag.

Meanwhile the common advice to infrastructure engineers is *don't build a
portfolio at all* — pinned repos plus LinkedIn cover it, and a stale site is
worse than none.

### 2. Respected infra engineers publish documents, not portfolios

Three sites were read in full: Glenn Klockwood's digital garden, Tyler
Langlois' tjll.net, and Jessie Frazelle's blog. None has a project grid or a
stat counter. They lead with prose identity or a publication list. Credibility
is externalised — ACM Queue and LWN bylines, named systems (Perlmutter,
Frontier, El Capitan), dated conference talks. Each is candid about limits
(Langlois: most of his code is in private repos; Klockwood calls his own job
title made up). The organising idea is personal to the author: a linked notes
graph, Tufte marginalia, numbered series.

**This validates the datasheet direction** — a document with numbered sheets is
exactly the kind of author-specific organising idea those sites have, and the
opposite of a card grid.

**It also exposes the limit of a visual fix, which Palash should know:** in this
field the strongest differentiator is not the theme, it is having external
artefacts to point at — writing, talks, a public postmortem, an open-sourced
piece of the paved-road library. The redesign makes the site unmistakable; it
cannot manufacture a byline. Out of scope here, flagged deliberately.

### Résumé facts not yet used on the site

From the PDF, material the current page under-uses: the end-of-day VaR cloud
proof of concept at TS Imagine (20% higher efficiency, 30% lower cost); the
70% disaster-recovery failover reduction; real-time VaR parity testing across
GCP and on-premises; the Docker Swarm to GKE migration; M.S. Computer Science
at 3.9/4.0. Content work, not theme work — recorded for a later pass.

### Divergence from the résumé's own identity

The résumé is a blue PlushCV template. The site no longer matches it. Either
the résumé moves to the datasheet palette or the two are allowed to differ;
Palash's call, not blocking.
