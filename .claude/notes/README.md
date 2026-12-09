# Notes: PhD Statements of Purpose

Sessions: 2026-11-28 (two sessions, WashU), 2026-11-30 (UIUC: Wang and Lazebnik paragraphs written),
2026-12-01 (UIUC: Wang paragraph revised after admissions feedback; ICT search was 9 unknowns; RenGen read,
idea for a paragraph using the ICT splat-to-face mapping is in `papers.md`; RenGen paragraph drafted, then
Rowan chose to target **Forsyth** and RenGen was judged a weak fit; *Generative Blocks World* downloaded and
read as the replacement), 2026-12-04 (UIUC: Forsyth / *Generative Blocks World* paragraph written and
checked through all four steps; exact texture-hint mechanism recorded in `papers.md`). Notes from
working sessions with Claude on PhD statements of purpose and the faculty papers in `papers/`.

- **WashU: submitted** (final version committed in `1cbef12`, `washu/personal_statement.tex`).
  The WashU-specific notes are kept as a record and as material to reuse.
- **UIUC: in progress. Deadline: 2026-12-15** (pushed back from 2026-12-01). The current file is
  `uiuc/personal_statement.tex` (UIUC calls it the "Academic Statement").
- **All three lab paragraphs are done** (Wang, Forsyth, Lazebnik). **Next: the closing paragraph**
  (line 38), started 2026-12-04 but still mostly WashU phrasing. See `statement-status.md`.
- **UMKC: in progress.** Target: Dr. Cheng Han (*Re-Imagining Multimodal Instruction Tuning*, MRT,
  `liu2025mrt`, now in `umkc/references.bib`). Paper notes added 2026-12-09 in `papers.md`. The Han
  paragraph (line ~28 of `umkc/personal_statement.tex`) is the next thing to write.

## Files in this folder

| File | What it holds |
|---|---|
| [README.md](README.md) | This index, current status, how to pick up again |
| [statement-status.md](statement-status.md) | UIUC to-do at the top; below it, the WashU paragraph-by-paragraph record |
| [critique.md](critique.md) | The full critique of the WashU draft, done without going easy (much still applies to UIUC) |
| [papers.md](papers.md) | Notes on each paper in `papers/`, with section and page references |
| [technical-qa.md](technical-qa.md) | Math and theory questions worked through (Manifold Mixup Thm 1, clamping in Rong & Ju, lexicase vs weighted losses, and more) |

## Where things stand

### UIUC (current)

- **Advisors targeted:** Dr. Yu-Xiong Wang (*Floating No More* / ORG, `man2025floatingnomore`),
  Dr. David Forsyth (*Generative Blocks World*, `vavilala2026blocksworld`) and Dr. Svetlana
  Lazebnik (ROVIS, `zhan2022rovis`). **All three lab paragraphs are done** (Wang and Lazebnik
  2026-11-30, Forsyth 2026-12-04). On 2026-12-01 the Wang paragraph was revised after an admissions reader said
  the ICT alignment wasn't tied closely enough to Wang's work. It now contrasts the per-axis
  scale search with ORG's single global scale. Paper notes are in `papers.md`; interview prep
  is in `statement-status.md`.
- **Next task: the closing paragraph.** It now names all three and lists Deep Learning Theory and
  Computer Vision (verify the course names), but the rest is still the generic WashU text.
- The opening says "geometrical and topological aspects of computer vision and graphics".
  Check that it still covers the Lazebnik (video tracking) paragraph.
- The opening, experience and ICT paragraphs are otherwise the final WashU text. The ICT
  ending now names UIUC.
- `uiuc/references.bib` still holds the WashU entries (TTE, SimLBR, VHS, Rong & Ju, etc.).
  They won't print unless cited, so they're harmless, but can be pruned. The ROVIS entry is
  arXiv-only (2022). Check whether it was published later.
- Rowan keeps some imperfect phrasing on purpose so it sounds human. Review for accuracy
  first, and don't re-flag kept style.
- Check UIUC's own requirements: length limit, whether citations and a references page are
  expected, and any prompts the Academic Statement must answer.

### WashU (submitted, record only)

- **Advisors targeted:** Dr. Nathan Jacobs (geospatial ML / vision) and Dr. Tao Ju
  (computational topology / geometry processing).
- `statement-status.md` and `critique.md` describe the WashU draft as of 2026-11-28. The
  submitted version fixed several items listed there (e.g. Telomere-to-Telomere, the math
  degree). Their critiques of the opening, experience and ICT paragraphs still apply to the
  UIUC copy wherever the text is unchanged.

### Accuracy notes (apply to every application)

- The manifolds study is informal (a professor and one classmate) and must never be called
  an independent study. Topology (done) and TDA (Spring 2027) are official independent studies.
- ICT: SuGaR was tried and abandoned (compute limits). The failed alignment was Polycam
  splats vs a COLMAP mesh; the final mapping used aligned Bentley iTwin Capture outputs.
  Details in `statement-status.md`.
- Career goal: run your own company *and* do research. Dr. Jacobs heard about the company
  on a call in summer 2026; keep other statements consistent with that.

## The guiding principle we settled on

You asked how to show interest without proposing solutions you can't defend. The answer
was to write 3–5 sentences per lab:

1. One accurate sentence on what the paper does.
2. One specific detail that caught your eye: a result, figure or stated limitation.
3. One connection to something you have actually done or studied.
4. What you want to learn or understand. Curiosity, not a solution.

Rule: **only include what you could discuss for 5+ minutes in an interview with the
paper's author.** (For WashU: Jacobs co-wrote SimLBR and TTE; Ju co-wrote VHS and
Persistence-guided. For UIUC: Wang is the last author on ORG with Liang-Yan Gui; Lazebnik
is the last author on ROVIS.) A good way to rely less on Claude: draft, check against the four
steps yourself, then ask Claude only for an accuracy check against the paper.

## Picking up on another machine

- The repo is in Syncthing (`~/syncthing/Sync/Documents/labs/grad-school-applications`)
  and in git. `uiuc/` was first committed in `f5f0838`. The 2026-11-30 evening edits (both
  lab paragraphs, these notes) are uncommitted, so commit or let Syncthing carry them to the
  other machine.
- Build: `nix develop`, then `latexmk -pdf uiuc/personal_statement.tex`. The flake gives
  you texliveFull, biber and texlab.
- Reading PDFs as text: `nix shell nixpkgs#poppler-utils -c pdftotext -layout papers/X.pdf out.txt`.
  pdftotext isn't installed globally. Claude's PDF reader also needs poppler for rendering.
- To resume with Claude, say: "Read `.claude/notes/` and continue with the UIUC statement"
  (or name the paragraph or faculty member you're on). Next up: the UIUC closing paragraph.
