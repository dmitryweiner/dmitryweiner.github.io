# Showcase: new projects and the move to dmitryweiner.github.io

Goal: add the projects made since the last update to the profile README and
to the showcase page, and move the page from the `dmitryweiner/dmitryweiner`
repository (served at `/dmitryweiner/`) to its own user-site repository
`dmitryweiner/dmitryweiner.github.io` (served at the root).

## Findings (before the decisions)

- The README and the page were last updated on 2026-11-16. They list
  Case Constructor, Space Radar, Synesthesia (4 repositories), ClayForm,
  Brain Trainer and two courses.
- Public projects with a live demo missing from both: Cast Builder,
  Plate Builder, maker-kit, MathSculpt, Demiurge (3 days old), Voice Modem
  (stage 5 of 7), Quantum Game, Hebrew Dictionary, Hebrew Verbs, Misparim,
  Alef-bet, Hebrew Trainer, Irida (7 commits, unaudited encryption). SDR
  Viewer (Rust TUI for the uConsole, 255 commits) has no web demo.
- `dmitryweiner/dmitryweiner` is the GitHub profile README repository: the
  README stays there, only the page moves.
- `dmitryweiner/dmitryweiner.github.io` did not exist yet. A user-site
  repository serves the root; project sites keep their `/<repo>/` paths.
- The old URL `https://dmitryweiner.github.io/dmitryweiner/` is in resumes
  already sent: `resume/resume.json`, `resume-full.docx/pdf`, five
  `custom/*/build.js` and two cover letters.
- `img.png` and `picture.jpg` in `dmitryweiner/dmitryweiner` are used by
  neither the README nor the page.
- The page is one hand-written `index.html` (inline CSS and JS, three canvas
  animations: the reaction-diffusion hero, the enclosure, the radar globe).

## Decisions

1. README: projects grouped into families. Why: a dozen loose items read
   as noise; families show the shared engineering.
2. A featured family "3D-printing tools": maker-kit, Case Constructor,
   ClayForm, Cast Builder, Plate Builder, MathSculpt. Case Constructor and
   ClayForm move into it. Demiurge is left out for now (too fresh).
3. SDR Viewer is a featured block of its own (source link, no demo).
   Voice Modem, Irida and Quantum Game are left out.
4. "Hebrew for Russian speakers" in More projects: Hebrew Dictionary,
   Hebrew Verbs, Misparim, Alef-bet. Brain Trainer stays in More projects.
5. Featured order: 3D-printing tools → Space Radar → Synesthesia →
   SDR Viewer.
6. Tech stack table: a few additions to the existing rows (ratatui, FFT /
   SDR, SQLite), structure unchanged.
7. The page has the same set as the README.
8. 3D section on the page: the family text next to the enclosure
   animation, then a grid of six cards (as Synesthesia's). The old anchor
   `#case-constructor` keeps working (on the Case Constructor card).
9. SDR Viewer section on the page: a canvas spectrum + waterfall animation
   with signal bursts, in the style of the other two; static under
   `prefers-reduced-motion`.
10. Hebrew apps on the page: a sub-block with four cards and the RU mark,
    as the courses have. Why: their interface is Russian only.
    The mark is text only, no flag emoji, on the courses too (asked
    midway: some readers react badly to the flag).
11. The page stays one static HTML file, no Vite/TS/tests: an exception to
    `~/projects/AGENTS.md`, recorded in this repository's `AGENTS.md`.
    Why: a single hand-made page with no logic worth unit tests. Deploy via
    GitHub Actions, publishing only the page (not plans or AGENTS.md).
12. The new repository starts from scratch: the first commit is a copy of
    the page at `dmitryweiner/dmitryweiner@7ca7ddd`. Why: that history is
    uploads and "Update README.md".
13. The old URL redirects: `dmitryweiner/dmitryweiner` keeps Pages with a
    tiny `index.html` that sends to `https://dmitryweiner.github.io/`,
    keeping the `#anchor`. Why: links in sent resumes must keep working.
14. `img.png` and `picture.jpg` are deleted from `dmitryweiner/dmitryweiner`.
15. Resume sources get the new URL: `resume.json` and the role resumes
    `frontend-engineer`, `ai-agentic-frontend`, `ai-teaching`, rebuilt.
    Vacancy resumes (`ever-ai-operator`, `moe-ai-builder`) and cover
    letters were sent and stay as they are; the redirect covers them.
16. No license file: the page is personal content, not a reusable app.

## Steps

1. Create the repository, commit the copy of the page (decision 12), then
   `AGENTS.md`, `CLAUDE.md` and this plan to `main`; push.
2. Branch `showcase-update`: the Pages workflow (decision 11), the new
   sections (decisions 7–10), meta descriptions and the hero link updated.
   Check in a browser at a phone and a desktop width, reduced motion
   included. Open a PR; Pages source set to GitHub Actions.
3. After the merge and the deploy: check `https://dmitryweiner.github.io/`.
4. `dmitryweiner/dmitryweiner`: the README (decisions 1–6, the showcase
   link to the root) straight to `main`; the redirect page and the deleted
   images (decisions 13–14) in a PR, merged only after step 3.
5. `resume`: the URL replaced (decision 15), `npm run build` and
   `node custom/<slug>/build.js` for the three role resumes, each still one
   page; committed.
