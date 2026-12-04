# Statement Status and To-Do

## UIUC (current): `uiuc/personal_statement.tex`

**Deadline: 2026-12-15** (pushed back from 2026-12-01).

Started 2026-11-30 from the submitted WashU statement, minus the Jacobs and Ju paragraphs.
Advisors targeted: **Dr. Yu-Xiong Wang** (ORG paper), **Dr. David Forsyth** (*Generative Blocks
World*) and **Dr. Svetlana Lazebnik** (ROVIS paper). Wang and Lazebnik paragraphs finished
2026-11-30; Forsyth paragraph finished 2026-12-04.

| Paragraph | Status | Next step |
|---|---|---|
| 1. Opening | Final WashU text | Check it still fits Wang + Lazebnik. It says "geometrical and topological aspects of computer vision and graphics"; ROVIS (video tracking) isn't geometric/topological, so the thread may need to widen. |
| 2. Experience | Final WashU text | Open critiques in the WashU record below (para. 2) still apply. The CII sentence here says "outdated MATLAB code"; the C++ fixes were in that code (keep consistent with the Lazebnik paragraph). |
| 3. ICT | Final WashU text, UIUC ending | Ending now reads "the University of Illinois Urbana-Champaign is a perfect fit." Other open critiques below still apply. |
| 4. Wang (ORG) | **Revised 2026-12-01** | An admissions reader said the ICT alignment wasn't tied closely enough to Wang's work. Revised to: independently generated splats/mesh → per-axis search vs ORG's single global scale → collapse → ground-plane priors. Accurate against Sec. 3.3 / Supp. A. Optional: delete the LaTeX comment on line 29 about the ORG name. |
| 5. Lazebnik (ROVIS) | **Done** | Accurate. Imperfect phrasing kept on purpose. Optional typo-level only: "extends Mask2Former" → "extends the Mask2Former"; "only cover" → "only covered". |
| 5b. Forsyth (*Generative Blocks World*, line 32) | **Done 2026-12-04** | Replaced RenGen (Forsyth 5th of 6 authors, weak fit; RenGen and topology drafts deleted from the source). Four steps: (1) primitive-based 3D image editor, variable number of primitives (Abstract, Sec. 1); (2) texture follows its primitive via which-primitive-each-pixel-hit + nearest point (Sec. 3.3, Algs. 1–2); (3) ICT: splats bound to closest mesh faces; (4) ICT data came pre-aligned, so: how does the correspondence hold up when fitting merges objects into one primitive (Fig. 8 caption). Accurate. Last open wording point: "copying the color of the nearest point" is right if read as nearest *3D* point (see `papers.md`, exact mechanism). Also: Lazebnik and Forsyth co-wrote *Shadows Don't Lie and Lines Can't Bend!* (CVPR 2024, arXiv 2311.17138), a possible bridge for the closing. |
| 6. Closing | **Started 2026-12-04, still mostly WashU text** | **Next task.** Now names Wang, Forsyth and Lazebnik and lists Deep Learning Theory and Computer Vision (verify these are real UIUC course names). Still to do: replace the generic WashU phrases (vibrant program, cutting-edge, countless courses, international prominence, convergence), one sentence on why these three together make sense, and the company + research goal (see WashU record, para. 6). "applying to University of Illinois" may want "the". |
| Formatting | Unchecked | UIUC length limit, citations, references page, required prompts. |
| Source cleanup | Before sharing | Delete the comments on line 29 (ORG name) and lines 36–37 ("% I will fix this later dad I promise", "% Also need to find classes…"). The RenGen and topology comments are already gone. |

**Writing style decision (2026-11-30):** Rowan keeps some imperfect grammar and sentence
structure on purpose so the statement sounds human. Don't re-flag kept phrasing; check
accuracy against the papers first.

### Interview prep from the lab paragraphs

**Wang / ORG (ICT alignment):**
- ORG fixes the ground at Z = 1 in a camera-centered, gravity-aligned frame. Reconstructions
  are scale-invariant / scale-ambiguous (Sec. 3.3; Supp. A). The ground fixes orientation and
  contact, not metric scale.
- ICT link: Polycam splats and a COLMAP mesh, each with its own scale and orientation.
  The true relation is a similarity transform: **7 unknowns** (3 rotation, 3 translation,
  1 scale). Don't claim ORG would have solved it (single-image, object-level vs multi-view,
  scene-level).
- **The search actually solved for 9 unknowns** (confirmed by Rowan 2026-12-01): a separate
  scale for x, y and z. That's an anisotropic scale, with 2 degrees of freedom the true answer
  never needs.
- Why the evolutionary search failed: the fitness rewarded pulling faces toward the splat
  cloud's center. With per-axis scale the search could squash two axes and keep the third,
  so the mesh went thin ("hot dog"). A single scale could only have made a small copy.
- If asked "what would you do differently": use one scale first (9 → 7). Known gravity and
  ground in both would then remove 2 rotations and the vertical translation: 7 → 4 (yaw, two
  ground-plane translations, scale), or 9 → 6 if the per-axis scale were kept.
- ORG's own scale handling, if probed: the output is defined only up to one scalar (ground
  at Z = 1). For evaluation, Supp. A calibrates with "a linear scaling following LeReS".

**Lazebnik / ROVIS (CII label propagation):**
- ROVIS is video *instance segmentation*, not label propagation. The link is carrying object
  identity across frames.
- Track query = a learned per-object embedding passed to the next frame's decoder. Each frame is
  re-segmented with no motion estimate. Training pairs are up to ±15 frames apart (UVO; ±5
  elsewhere), even in reverse order (Sec. 3.2).
- CII: drone footage of bridges, with classes for the deck underside, piers and pier footings.
  **Plain single-scale Lucas–Kanade** (from an abandoned MATLAB class project; Rowan fixed the
  C++ errors). It assumes small motion between frames and texture in each window; drone motion,
  plain concrete and parallax at pier edges break this. Result: labels bled into neighboring
  classes or disappeared.
- Good interview answer: "It used single-scale LK, which assumes small motion; I've since
  learned pyramidal (coarse-to-fine) LK exists for that, and low texture on concrete would still
  be a problem." Keep pyramidal LK *out* of the statement.
- Self-check: explain out loud, with no notes, (1) what a track query is and why it's the
  opposite of LK, and (2) why LK broke on drone footage of concrete.

**Forsyth / Generative Blocks World (ICT splat-to-face ↔ texture hint):**
- What "nearest point" means (Algorithms 1–2): one 3D point per pixel, where its ray hits a
  primitive. For an edited-view pixel: undo the primitive's edit, brute-force nearest 3D point among
  the *same primitive's* points in the original view, keep if d ≤ 0.005, confidence 1 − d/d_max.
  The colour is bilinearly sampled from that point's original pixel. Confidence < 0.1 skipped.
- Low-confidence regions are dilated by 9 px and left for FLUX to generate (App. A.2). That mask is
  where the step 4 question lives.
- Fig. 8 cause: sparse depth in clutter or near image edges makes fitting merge adjacent objects
  (bottle and paper towel); then the texture follows the wrong object.
- ICT parallel and its limit: both are nearest searches in 3D (splat centre → closest face via
  parry3d; edited point → nearest original point). ICT's mesh and splats came pre-aligned from one
  iTwin Capture reconstruction, so the proxy was never wrong; Blocks World *fits* its proxy.
- Don't propose speeding up Algorithm 1 (only 1–2 s, and their inpainting already uses a KD-tree).
  Don't say Blocks World uses splats or meshes.
- Self-check: explain out loud (1) a convex polytope as an intersection of half-spaces and why
  LogSumExp, (2) how primitives are fit with no ground-truth primitives, (3) the texture hint, steps
  1–4 above.

**Not chosen:** the multi-objective angle on ROVIS (fixed λcls = 2, λmask = 5 from
Mask2Former). It's thin and repeats the WashU/TTE angle.

---

# WashU record (submitted)

The state of each paragraph in `washu/personal_statement.tex` as of 2026-11-28 (second
session). The application was submitted afterwards; some items below were fixed in the
final version and are not re-checked here.

## What's left, at a glance

| Paragraph | Status | Next step |
|---|---|---|
| 1. Opening (Minecraft) | Not revised | Rewrite around the research thread; mention the math degree. |
| 2. Experience | Lightly edited | Fix "Telemore" and "based off"; give question, contribution and result for each role. |
| 3. ICT | Lightly edited | Credit the speedup to its real cause; turn the last sentence into a transition. |
| 4. Jacobs | **Done** | You're keeping it as is. Optional polish only. |
| 5. Ju | **Done** | Optional polish only. |
| 6. Closing | Lightly edited | Replace the generic phrases with one specific sentence per advisor. |
| Structure | Unresolved | The opening has to set up the geometry/topology thread. |

**Suggested order:**
1. Fix the errors (quick, highest cost): Telomere, "based off", the ICT speedup cause, the missing math degree.
2. Rewrite the opening around the thread. This changes how everything else reads.
3. Rewrite the closing with specific sentences for each advisor.
4. Tighten the experience and ICT paragraphs.

---

## Facts to keep accurate

- **The manifolds study is informal, not an official independent study.** You study smooth
  manifolds with a professor and one classmate; it isn't on the transcript. Describe it as
  "studying smooth manifolds with a professor and a classmate" (or name the professor if
  they're a recommender). Never call it an independent study.
- **Topology** was an official independent study (completed). **TDA** is an official
  independent study, Spring 2027, covering persistent homology.
- The manifolds study is mentioned once, in the Jacobs paragraph. Keep it out of the Ju
  paragraph so it isn't repeated.
- **Evolutionary computation:** you took a course and rewrote PushGP in Rust (on your
  GitHub). It's introduced in the Jacobs paragraph. Consider putting the repo link on the CV.
- **ICT alignment attempt (corrected 2026-11-30):** SuGaR was tried but ran into
  compute limits; it was **not** used for any result. Never say SuGaR produced the
  splats or the mesh.
  - **Failed attempt:** Polycam made the Gaussian splats; COLMAP was used to make a mesh of
    the same scene. Two independent reconstructions, so they differed by an unknown
    similarity transform (rotation, translation, scale: 7 unknowns). You tried an
    evolutionary algorithm over candidate rotations, translations and **per-axis** scales
    (9 unknowns, confirmed 2026-12-01); the best results made the mesh look very thin
    ("like a hot dog").
  - **What worked:** Bentley iTwin Capture produced splats and a mesh that were already
    aligned. The 7M-splat / 350K-face mapping in the ICT paragraph used that data.
  - If both appear in a statement, make clear which data each part used.
  - **Cause of the collapse (settled 2026-12-01):** per-axis scale plus a fitness that
    rewarded pulling faces toward the splat cloud's center. This is what the UIUC Wang
    paragraph now says.
  - **Still unknown, minor:** did the fitness measure mesh→splat only, or both directions?
    Other possible contributors: a mirror flip between Unity importers (unreachable by
    rotations, since O(3) has two components) or a poor COLMAP mesh.
- **Career goal:** you want to run your own company *and* do research. You told Dr. Jacobs
  about the company on a call in summer 2026, so the statement must stay consistent with that.

## Overall structure problem (unresolved)

The opening says your interests "center on computer vision and graphics", but the lab
paragraphs are about **geometry and topology**: of learned representations (SimLBR's
manifold question) and of shapes (VHS, Rong & Ju). A reader should know that thread from
the first paragraph; right now it only becomes clear in paragraph five.

It ties together:
- the math degree and the topology / manifolds study
- the TDA independent study (Spring 2027, persistent homology)
- the manifold question in SimLBR (Jacobs)
- persistent homology in VHS and Persistence-guided (Ju)
- the ICT geometry work (Gaussian splats onto meshes)

It's also the argument for applying to *both* advisors: Jacobs and Ju are in different
areas, and this thread is what connects them.

---

## Paragraph 1: Opening (Minecraft). NOT REVISED

- [ ] Cut the Minecraft story to one sentence at most (it's ~120 words now and says
      nothing about research), or drop it.
- [ ] Use the space for the research thread above and what you want to work on.
- [ ] **Mention the math degree.** It isn't anywhere in the statement now (it was lost with
      the old Ju paragraph). If it's a second degree or a double major, say so; that also
      explains the timeline (sophomore in 2022, independent studies in 2027).
- [ ] "These experiences put me on the computer science path, building prototypes, and
      investigating different sub-fields": the list isn't parallel.
- [ ] Vague phrases: "many years of drilling down into the details", "potential broader
      applications in society".
- [ ] "computer vision and graphics" doesn't match the lab paragraphs. Replace it with the thread.

## Paragraph 2: Experience (Hunter, Missouri S&T Center for Intelligent Infrastructure, REU). LIGHTLY EDITED

Done: "Futhermore" removed; "annotating" → "annotation".

Errors:
- [ ] **"Telemore to Telemore" → "Telomere-to-Telomere (T2T)".** The most damaging error left.
- [ ] "based off" → "based on"
- [ ] "half of my sophomore year during 2022" → "in 2022, during my sophomore year"
- [ ] "a pipeline to prepare images for annotation still used today" reads as if the
      annotation is still used → "a pipeline, still in use today, that prepares images for annotation"

Substance (the paragraph is a résumé in prose; the CV already lists these roles):
- [ ] For each role, give the question, what *you* did, the result, and what it taught you
      or how it led to the next role.
  - Center for Intelligent Infrastructure: "a fully-featured, label-propagating prototype"
    with no outcome. Did it work, how accurate was it, was it used? "they were using
    outdated MATLAB code": who is "they"?
  - REU: "gain basic knowledge" and "trained a basic … model" undersell you twice. Give a
    result or drop "basic".
- [ ] Cut "I read *Attention is All You Need*" and the Caduceus citation (padding).
- [ ] Consider cutting the YOLO review citation too. Keep citations for the faculty papers.
- [ ] The opening sentence ("My professional experiences include machine learning with
      relevant applications to…") is filler. Start with the first role.

## Paragraph 3: ICT internship. LIGHTLY EDITED

Done: "I am prepared to pursue a PhD" → "I feel confident in my ability to pursue
PhD-level research" (but see the last item).

- [ ] **The speedup is credited to the wrong cause.** ~1000 splats/s × 7M splats ≈ 2 hours,
      against < 5 s: a >1000× speedup. That isn't "C# was too slow". It's almost certainly
      parry3d's acceleration structure (a BVH) plus rayon parallelism, compared with what
      was likely brute force. Say what actually made it fast; Ju will notice.
- [ ] "With these experiences under my belt, my most recent research experience…": as
      written, "my research experience" has the experiences under its belt, and the phrase
      is a cliché. Start with the internship.
- [ ] "points in ℝ³ with metadata" undersells splats. They're anisotropic Gaussians, and
      you presumably mapped their centers. Say so.
- [ ] Say *why* the mapping mattered (e.g. assigning each splat to a face so splats share
      the mesh's collision or physics response). "Giving Gaussian splats physics properties
      in conjunction with an underlying mesh" is vague.
- [ ] "our approach": make clear what was *yours*.
- [ ] "I was gratified to learn that my summer work was presented…": say by whom.
- [ ] **Last sentence:** "a proper geometrical, artificial intelligence, and geospatial
      background" is a self-assessment and overclaims ("geospatial" especially). It's also
      where the statement moves into the lab paragraphs, so use it as a transition: what
      the ICT work showed you about real, messy geometric data.

## Paragraph 4: Jacobs (TTE + SimLBR). DONE

Rewritten from scratch using the four steps. The content is accurate: TTE's partitions and
tokens, each loss helping different tasks (Sec. 4.2 ablations), lexicase avoiding
aggregation, SimLBR's DINOv2/DINOv3 result (Table 5) and the authors' manifold hypothesis.
You've decided to keep it, even though it's a little choppy.

Optional polish (from the last review, not applied):
- [ ] "Next, *SimLBR*…" reads like a list. Consider "In *SimLBR*…".
- [ ] Define "LBR" when you first write "Latent Blending Regularization".
- [ ] "The authors suspect the geometrically smooth manifold condition is not met" →
      "The authors suspect that weaker embeddings lack the smooth manifold structure that
      blending assumes."
- [ ] "motivates me to want to understand" → "makes me want to understand" or "motivates
      me to understand".
- [ ] "Spherical Voronoi partitions … which concentrate": add a comma before "which".

Not for the statement, but useful if Jacobs asks: TTE fixes λ_recon = 100 and
λ_align = 0.1 (Eq. 8) and never sweeps them; the ablations only remove whole losses. In
appendix Table 1, coordinate conditioning gains on EcoRegion (+2.5) and California
Housing (+0.112) but loses on Biome (−6.1), so the averaged score hides a trade-off.

## Paragraph 5: Ju (VHS + Persistence-guided). DONE

Accurate and follows the four steps. Done:
- [x] Named Dr. Ju in the opening sentence
- [x] Spelling, "two-parameter persistence", pseudo-void grammar, "Spring 2027", lowercase
      "topology", repeated "before skeletonization"
- [x] Added Rong & Ju (they replace the core and neighborhood with a user-specified number
      of components, handles and voids; their paper cites VHS by name as needing them)
- [x] Split topology (official) from manifolds (informal, now in the Jacobs paragraph)
- [x] Deleted the old commented-out Ju paragraph

Optional polish (you chose to keep it simple, which is fine):
- [ ] "Rong and Ju removed VHS's core and neighborhood" could read as if they edited VHS.
      Alternative: "replace the core and neighborhood that VHS requires with…".
- [ ] "pseudo-voids seem to sit in that gap" is a little vague. Alternative: "…which appear
      along the radius direction, seem to be one reason a separate step is needed."
- [ ] The shared limitation was left out by choice (VHS Sec. 6: "might not be the most
      geometrically appealing"; Rong & Ju Sec. 8: "often have a non-smooth appearance").
      It's available if the closing needs a specific Ju research direction.

## Paragraph 6: Closing. LIGHTLY EDITED

Done: "Sincerely, Rowan" removed; "applying to Washington University" added.

- [ ] Generic phrases to replace: "vibrant program", "cutting edge research", "countless
      courses", "exceptional research tradition and international prominence",
      "convergence between my goals and the strengths".
- [ ] "As I browsed the web pages of the CS department" sounds casual. You read their
      papers, so you don't need to mention browsing.
- [ ] Replace with one specific sentence per advisor about what you'd work on (the
      material is in the lab paragraphs), plus one sentence on why the pairing makes sense
      (the geometry/topology thread).
- [x] Course names verified by you (Computational Geometry, Computer Vision, Large Language
      Models are real WashU course names).
- [ ] Optional: "Large Language Models" doesn't connect to anything else in the statement.
      Keep it only if you can say why it fits.
- [ ] "research at a university or running my own company" reads as undecided. **Decision:
      bridge them, don't pick one.** You told Dr. Jacobs on a call this summer that you
      want to run your own company, and you also want to do research. Present it as one
      goal: a company built on research, with the PhD as where you learn to do that research.
      Strongest version: tie the company to the geometry/topology thread (e.g. making real,
      noisy scans usable), if that's the kind of company you mean. Avoid wording that makes
      the PhD sound like a stepping stone ("after I complete my studies…").
- [ ] **Mention the call with Dr. Jacobs** (summer 2026), plus something specific you
      discussed. It's concrete and consistent with what he already knows about your goals.

## Formatting

- [ ] Check whether WashU wants citations in the SoP and whether it has a page limit. A full
      references page is unusual.
- [ ] If you cut the Attention, Caduceus and YOLO sentences, their entries disappear from
      the bibliography automatically (biblatex only prints cited entries).
