---
name: westlakethesis
description: Use when working on this repository — the architecture of the Westlake dissertation class, its four modes, its key-value interface, and the artwork and colour constants it ships.
license: MIT
compatibility: opencode
metadata:
  audience: maintainers
  scope: project
---

# WestlakeThesis

One `expl3` class serves a Ph.D. thesis, a slide deck, a poster and the class documentation; the four
modes are DocStrip optionlists of a single `westlakethesis.dtx`.  What this skill adds over reading
the dtx is the reason the modes are cut where they are, how a document's keys reach the beamer theme,
and why the artwork is a build artefact of an ignore-mostly source directory.

## Repository rules

Repository etiquette, LaTeX writing style, `expl3` source style, manuals and DocStrip, the git/PR
workflow and tooling upkeep are **machine-global**: see the `repo-rules` skill.  This skill carries
only the project's architecture.

## Background

The class is loaded with a `mode` key; each mode is the DocStrip optionlist of the same name and is
loaded at run time with `\file_if_exist_input:nF` on `wu-<module>.code.tex`, so the same `.cls`
decides which modules it needs and reports a missing one.  The user-facing surface is `\westlakeset{key = value, ...}` with a `l3keys` option list, a
slash-separated field syntax for the parsed values (`author = {Name, Unit}/Short`), and `\affil`,
`\corresponding`, `\commitment` for the list-like fields.

The beamer and poster modes are thin: they load `beamertheme-westlake` and then translate the class's
keys into the theme's interface, because a user should not have to know that a theme exists.  The
theme owns the layout, the class owns the content and the class options.

## Current work

| mode | optionlist | produces |
|---|---|---|
| `thesis` | `<thesis>` | cover pages, the official front matter, the body and the bibliography |
| `beamer` | `<beamer>` | the presentation, on top of `beamertheme-westlake` |
| `poster` | `<poster>` | the poster title page and the `beamerposter` layout |
| `usrdoc` | `<usrdoc>` | the class documentation itself, with `docext` and `l3draw` |

The `depend`, `kernel` and `params` optionlists are shared infrastructure and load first.

## Conventions

- **Colours.**  `Knowledge Orange = F18B1C` and `Exploration Blue = 00498F` are defined once, with
  `\color_set:nnn { ... } { HTML } { ... }`, at the top of the class.  The beamer and poster modes
  pass the blue down as the theme's `themeHTML`; the orange stays the theme's `accentHTML` default.
  Anything that renders a Westlake colour must be traceable to those two values.
- **Artwork.**  `resources/` holds the tracked SVG sources plus two untracked masters:
  `westlake-paint.png` for the backgrounds and `cnen.ai` for the Chinese and Latin wordmark glyphs;
  `media/` holds the six derived PDFs/PNGs that are shipped and tracked.  The SVG sources, the
  `\hologo` l3draw paths in `westlakethesis.dtx` and the shipped PDFs must agree on the glyph
  outlines and on both colours; a wrong value in either place is the regression this repository has
  already hit once.  The wordmarks share one uniform scale taken from the master — never scale
  `WESTLAKE` and `UNIVERSITY` independently.
- **Interface direction.**  A key that configures the theme is handled in the class and forwarded
  (`\posterleftlogo`, `\posterrightlogo`, the `\usetheme` option list); the theme never learns a class
  key name.
- **Versions.**  `build.lua` (`version`, `date`, `changelog_tags`) and the `\GetIdInfo` line move
  together, and a new `\changes{version}{YYYY/MM/DD}{...}` entry is what produces the changelog.

## Workflows and validation

```bash
l3build check --dev    # both engines; the pass criterion is "All checks passed"
l3build doc            # manual and the three demos; the beamer/poster modes are only covered here
```

The `.tlg` reference output is the numeric criterion for the tests; for the demos it is the absence
of `! ` errors plus the expected fill colours in the produced PDFs.
