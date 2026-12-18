# DESIGN.md — tacco.is-a.dev

Direction chosen by the owner (session, 2026-12-18): **editorial paper & ink**.

## Identity

Tacco, a self-taught developer. The page should read like a personal
zine or small newspaper: ink printed on warm paper, hairline rules, a nameplate,
entries instead of cards. Nothing glows, nothing floats.

## Palette

| Role | Value | Reason (one line) |
|---|---|---|
| Paper (background) | `#f4f0e6` | Warm cream reads as printed paper, not a screen |
| Ink (text) | `#191714` | Near-black warm ink, maximum contrast for body text |
| Ink muted (secondary) | `#5a5348` | Secondary text still passes WCAG AA on paper (6.3:1) |
| Accent (single) | `#b5341c` | One vermilion, the classic editor's red: links, numerals, focus, nothing else |

Core palette: paper + ink. One accent. Neutral tones do not count (R-29).

## Typography

| Role | Face | Reason (one line) |
|---|---|---|
| Display / nameplate | Fraunces (opsz axis, 500–700) | Wonky old-style serif with real print character, not an AI-default face |
| Body | Newsreader (400/500 + italic) | An editorial text face built for long reading on paper tones |
| Numerals / dateline | Newsreader, old-style figures | Keeps numbers in the print idiom |

No monospace. Uppercase letterspaced labels only for the dateline, small and rare.

## Identity motif

**Concentric rings with nodes**, borrowed from Tacco's own project `radial-qr`
(a circular visual data encoding system). It appears as:

- a ring mark beside the nameplate,
- small ring numerals (01, 02, 03) as section and entry markers.

This motif is the one repeated gesture that makes the page belong to Tacco.
At its center sits the Python logo, official path data from python.org, rendered
in ink (currentColor): an established brand mark, not invented decoration, and
the owner requested it explicitly. Monochrome ink was chosen over the brand's
two-tone colors so the mark reads as printed on the paper theme (R-25 contrast).

## Dials

- **ENERGY 1** (calm): GOV.UK-adjacent restraint, serif voice, no decoration beyond the motif.
- **RHYTHM 2** (consistent with a few breaks): masthead, lede with drop cap, an index nav,
  a uniform work list (articles in one editorial two-column rhythm, the lead set larger),
  a list-like contact section, a colophon. Sections differ from each other; entries inside
  the work list stay in one rhythm.
- **MOTION 1** (hover only): underline and ink-state changes on hover/focus. No scroll effects.

## Layout rules

- Hairline rules (1px ink) structure the page like a broadsheet; no shadows, no blur.
- Border radius 0 everywhere: print has no rounded corners (R-11, consistent).
- Entries are articles with varied grids, not uniform cards (R-14).
- Fixed light theme: the paper-and-ink identity is the brand, so no theme toggle (R-21).
- Only real content: three real repositories, three real contact links, no statistics,
  no testimonials (R-17, R-18, R-36, R-38).
- New public repositories are appended at view time from the GitHub API (loading and
  error states included, static list as fallback), but only when the owner opts in by
  adding the topic `portfolio` to the repo on GitHub. Their copy is the repo's own
  description, never rewritten by a model; the three curated entries keep hand-written
  copy.
