# Full Critique of the Statement (2026-11-28)

You asked for honest criticism ("don't go easy") before an admissions reader at another
school sees it. This file keeps the substance of that critique, ordered by how much each
problem costs you. Paragraph status and to-dos are in `statement-status.md`.

## Top-line verdict

The draft reads as a list of things you've done and read, not a statement of what research
you want to do and why you can do it. The paragraphs about the labs have the right
instinct: you read the papers, looked at the code and asked questions. But the first
versions had technical errors and misreadings the authors would catch immediately. Those
paragraphs carry the most weight, so they were the most dangerous.

The raw material is better than the draft shows: you read code and not just abstracts,
you found an open question in SimLBR, and you have real geometry engineering behind you.

---

## 1. Technical errors (highest cost)

### Ju paragraph, first version (since rewritten)

- **The envelope idea is the paper's own stated future work.** Rong & Ju, Sec. 8
  (Limitations): "A possible solution is to apply our method to a partial filtration
  constructed from an 'envelope' around the input shape, similar to [Zeng et al. 2020]."
  The draft presented it as your own connection and said it was "not mentioned in the paper".
- **"Active pairs"** already has a precise meaning (Sec. 5.1: f(b) < 0 < f(d)). Make sure
  anything you claim to see in the code isn't just that definition. The core /
  neighborhood times 0/1/2 are how **VHS** builds its filtration (VHS Sec. 4.2).
- **Clamping f doesn't reduce compute cost.** See `technical-qa.md`.
- **Rong & Ju argue against core/neighborhood inputs.** The paper says those methods
  "place the burden on the user". Bringing them back only makes sense for efficiency, with
  the envelope chosen automatically.
- **The VHS limitation was misread.** VHS Sec. 6 says the repairs are "deliberately small,
  but they might not be the most geometrically appealing" (a one-voxel-thin bridge where a
  thicker one would fit better). The problem is geometric quality, not size.
- **The PointNet idea doesn't fit.** PointNet works on point clouds and VHS on voxels;
  PointNet is a classifier and segmenter, not a gap-filler; and a learned fill gives no
  topological guarantee, which is the whole point of both papers.
  - A stronger idea, mentioned but **not** recommended for the SoP: both papers generate
    topologically valid candidates and pick among them by a geometric cost (Rong & Ju use
    a weighted independent set). *Learning that cost* would keep the guarantee and target
    the geometric-quality limitation both papers share.

### Ju paragraph, second version (since rewritten)

- "the cleaning of skeletons": VHS cleans the **voxel shape before** skeletonization.
- Calling pseudo-voids "an edge case" undersells the paper. VHS Sec. 3.3 defines them
  formally: a birth in H₂ under the distance (thickening) filtration. They're removed by a
  separate watershed step.
- The good hook (now in the draft): VHS Sec. 5 says two-parameter persistence over
  threshold and radius would be ideal "but such an approach is not computationally
  feasible". Pseudo-voids live along the radius direction.

### Jacobs paragraph (still the original; rewrite pending)

- **"I see the two sides of the argument."** Manifold Mixup isn't on either side of the
  fake-detection argument. It's a general regularizer for classification.
- "Harder to follow": admitting difficulty isn't a research insight.
- "after seeing the word 'manifold' printed": your interest sounds like it came from a keyword.
- "end of section 5.5": the DINOv2 discussion is in the **middle** of Sec. 5.5.
- **The TTE proposal:** a_loc is a softmax distribution over tokens (Eq. 3), so adding
  g(t) to it breaks it. Time would have to enter before the softmax, or condition f(x).
  **Decision: cut the proposal**, don't fix it.
- The timestamp hitch is raised and never resolved. (Possible way around it, unverified:
  TTE's image encoder was pretrained on SSL4EO-S12, TTE ref. 47, a *multi-temporal*
  Sentinel-2 dataset, and Sentinel-2 acquisition dates are usually in product metadata.)

### Experience and ICT paragraphs

- **"Telemore to Telemore" → Telomere-to-Telomere (T2T).**
- **ICT speedup misattributed.** See `statement-status.md`, paragraph 3.
- "Points in ℝ³ with metadata" undersells Gaussian splats.

## 2. Structure and argument

- No research identity. Use the unifying thread (geometry/topology of shapes and of
  learned representations).
- The best asset (topology / manifolds study, math B.S.) is buried at the end of the Ju
  paragraph. Move it to the opening.
- The Minecraft opening wastes ~100 words.
- The experience paragraph is a résumé in prose. Give question, contribution, result and lesson.
- "With a proper geometrical, AI, and geospatial background…" is an unearned overclaim.
- The closing paragraph is generic and could be pasted into any application.
- "Sincerely" doesn't belong in a statement of purpose.

## 3. Line-level fixes (original draft)

- Futhermore → Furthermore; based off → based on; SatClip → SatCLIP
- "train a model similar to PointNet to fill gaps in" (awkward; moot now)
- "Rong's paper" → "Rong and Ju's paper". Ju is the reader.
- "This implementation is partially complete upon viewing the C++ code" → "In the C++ code, I found that…"
- TTE is used before it's defined.

## 4. Verify before submitting

- Whether WashU wants citations or a references page in the SoP.
- WashU course names.
- Any idea you include: could you defend it for 20 minutes with the paper's author?
