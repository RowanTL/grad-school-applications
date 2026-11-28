# Notes: WashU PhD Statement of Purpose

Session date: 2026-11-28. Notes from a working session with Claude on the WashU CS PhD
statement of purpose (`washu/personal_statement.tex`) and the faculty papers in `papers/`.

## Files in this folder

| File | What it holds |
|---|---|
| [README.md](README.md) | This index, current status, how to pick up again |
| [statement-status.md](statement-status.md) | Paragraph-by-paragraph state of the draft and a to-do list |
| [critique.md](critique.md) | The full critique of the statement, done without going easy |
| [papers.md](papers.md) | Notes on each paper in `papers/`, with section and page references |
| [technical-qa.md](technical-qa.md) | Math and theory questions worked through (Manifold Mixup Thm 1, clamping in Rong & Ju, and more) |

## Where things stand

- **Advisors targeted:** Dr. Nathan Jacobs (geospatial ML / vision) and Dr. Tao Ju
  (computational topology / geometry processing).
- **Ju paragraph:** rewritten twice and close to done. You plan to add a part on Rong & Ju's
  *Persistence-guided Prescribed Topological Simplification* next.
- **Jacobs paragraph:** still the original draft, which has several technical errors.
  **This is the next big rewrite.** See `statement-status.md` and `critique.md`.
- **Opening, experience and closing paragraphs:** not yet revised. The critique applies.
- **Bibliography:** `verma2019manifoldmixup` and `dhakal2026simlbr` were added to
  `washu/references.bib`.
- The old Ju paragraph is still in the `.tex`, commented out. Delete it before sharing the
  source with your reviewer.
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
  and in git. `papers/` and `.claude/` were untracked when this was written. Commit them,
  or rely on Syncthing, so they reach the other machine.
- Build: `nix develop`, then `latexmk -pdf washu/personal_statement.tex`. The flake gives
  you texliveFull, biber and texlab.
- Reading PDFs as text: `nix shell nixpkgs#poppler-utils -c pdftotext -layout papers/X.pdf out.txt`.
  pdftotext isn't installed globally. Claude's PDF reader also needs poppler for rendering.
- To resume with Claude, say: "Read `.claude/notes/` and continue with the Jacobs
  paragraph" (or the Rong part).
