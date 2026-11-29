# Notes: WashU PhD Statement of Purpose

Sessions: 2026-11-28 (two sessions). Notes from working sessions with Claude on the WashU
CS PhD statement of purpose (`washu/personal_statement.tex`) and the faculty papers in `papers/`.

## Files in this folder

| File | What it holds |
|---|---|
| [README.md](README.md) | This index, current status, how to pick up again |
| [statement-status.md](statement-status.md) | Paragraph-by-paragraph state of the draft and a to-do list |
| [critique.md](critique.md) | The full critique of the statement, done without going easy |
| [papers.md](papers.md) | Notes on each paper in `papers/`, with section and page references |
| [technical-qa.md](technical-qa.md) | Math and theory questions worked through (Manifold Mixup Thm 1, clamping in Rong & Ju, lexicase vs weighted losses, and more) |

## Where things stand

- **Advisors targeted:** Dr. Nathan Jacobs (geospatial ML / vision) and Dr. Tao Ju
  (computational topology / geometry processing).
- **Jacobs and Ju paragraphs: done.** Both follow the four steps below and are accurate
  against the papers. You've chosen to keep them simple. Optional polish is listed in
  `statement-status.md`.
- **Next:** fix the remaining errors (Telomere, "based off", the ICT speedup cause, the
  missing math degree), then rewrite the opening around the geometry/topology thread, then
  the closing. The full list and suggested order are in `statement-status.md`.
- **Accuracy notes:** the manifolds study is informal (a professor and one classmate) and
  must never be called an independent study. Topology (done) and TDA (Spring 2027) are
  official independent studies.
- The old Jacobs paragraph is still in the `.tex`, commented out. Delete it before sharing
  the source with your reviewer. (The old Ju paragraph is already gone.)
- **Bibliography:** `verma2019manifoldmixup` and `dhakal2026simlbr` were added to
  `washu/references.bib`. Manifold Mixup is no longer cited in the statement, so it won't print.
- **Plan:** after these revisions, someone who decides graduate admissions at another
  school will review the statement.

## The guiding principle we settled on

You asked how to show interest without proposing solutions you can't defend. The answer
was to write 3–5 sentences per lab:

1. One accurate sentence on what the paper does.
2. One specific detail that caught your eye: a result, figure or stated limitation.
3. One connection to something you have actually done or studied.
4. What you want to learn or understand. Curiosity, not a solution.

Rule: **only include what you could discuss for 5+ minutes in an interview with the
paper's author.** Jacobs co-wrote SimLBR and TTE; Ju co-wrote VHS and Persistence-guided.

## Picking up on another machine

- The repo is in Syncthing (`~/syncthing/Sync/Documents/labs/grad-school-applications`)
  and in git. `papers/` and `.claude/notes/` were committed in `747f9fb`. Later edits to the
  notes and the statement need a new commit (or Syncthing) to reach the other machine.
- Build: `nix develop`, then `latexmk -pdf washu/personal_statement.tex`. The flake gives
  you texliveFull, biber and texlab.
- Reading PDFs as text: `nix shell nixpkgs#poppler-utils -c pdftotext -layout papers/X.pdf out.txt`.
  pdftotext isn't installed globally. Claude's PDF reader also needs poppler for rendering.
- To resume with Claude, say: "Read `.claude/notes/` and continue with the opening
  paragraph" (or whichever item in `statement-status.md` is next).
