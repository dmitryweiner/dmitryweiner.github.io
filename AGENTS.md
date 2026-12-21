# dmitryweiner.github.io

The project showcase, served at <https://dmitryweiner.github.io/>. The
profile README is a separate repository, `dmitryweiner/dmitryweiner`; the
two list the same projects and are updated together.

## Exceptions to `~/projects/AGENTS.md`

- One static `index.html` with inline CSS and JS: no Vite, TypeScript,
  linters or unit tests, no i18n (English only), no PWA. Why: a single
  hand-made page with no logic worth testing (plan of 2026-12-21,
  decision 11).
- No license file: personal content.

## Invariants

- Only `index.html` is published (`.github/workflows/pages.yml` copies it
  into the artifact); plans and these instructions are not.
- Mobile first; every canvas animation stays still under
  `prefers-reduced-motion`.
- Section anchors are public links (`#case-constructor`, `#space-radar`,
  `#synesthesia`, …): renaming one breaks links in sent resumes.
- `https://dmitryweiner.github.io/dmitryweiner/` redirects here from the
  `dmitryweiner/dmitryweiner` repository, keeping the anchor.

## Checking a change

Open `index.html` in a browser at a phone width (390 px) and a desktop
width, once with reduced motion emulated. No build step.

## Plans

- [2026-12-21 New projects and the move here](plans/2026-12-21-showcase-move-and-new-projects.md)
