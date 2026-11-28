# Statement Status and To-Do

The state of each paragraph in `washu/personal_statement.tex` as of 2026-11-28.

## Overall structure problem (unresolved)

The draft reads as a list of things you did and read, not as a statement of the research
you want to do. A reader can't say in one sentence what you want to work on.

**The suggested unifying thread:** geometry and topology, of shapes *and* of learned
representations. It ties together:
- the math B.S. and the topology / manifolds independent studies (completed)
- the TDA independent study (Spring 2027, persistent homology)
- the manifold question in SimLBR (Jacobs)
- persistent homology in VHS and Persistence-guided (Ju)
- the ICT geometry work (Gaussian splats onto meshes)

Put that thread in the first paragraph and organize the rest around it. Without it, the
Jacobs and Ju halves read like two unrelated applications stapled together.

---

## Paragraph 1: Opening (Minecraft). NOT REVISED

- Cut or shrink it heavily. Committees see many "I was ten and…" openings, and it says
  nothing about research.
- Use the ~100 words for the research thread above.
- Move the math B.S. and topology studies up here. They're your strongest asset and are
  currently buried.

## Paragraph 2: Experience (Hunter, Missouri S&T Center for Intelligent Infrastructure, REU). NOT REVISED

To do:
- [ ] **"Telemore to Telemore" → "Telomere-to-Telomere (T2T)".** This is serious: it's the
      name of a landmark genome dataset.
- [ ] "Futhermore" → "Furthermore"; "based off" → "based on"
- [ ] "sophomore year during 2022" → "in 2022, during my sophomore year"
- [ ] For each role, give the question, what *you* did, the result (numbers if possible),
      and what you learned. Right now:
  - The Missouri S&T Center for Intelligent Infrastructure: "fully-featured prototype"
    with no outcome. Was it used, and how accurate was it?
  - REU: "trained a basic … model" with no metrics. Quantify it or drop "basic".
- [ ] Drop "I read *Attention is All You Need*" and the YOLO review / Caduceus citations.
      Reading famous papers isn't an accomplishment, and those citations read as padding.
      Keep citations for the faculty papers.
- [ ] The timeline raises a question: sophomore in 2022, math B.S. coursework in 2027. If
      it's a second degree or double major, say so in half a sentence.

## Paragraph 3: ICT internship. NOT REVISED

Your strongest technical paragraph, but:
- [ ] **The speedup is misattributed.** ~1000 splats/s × 7M splats ≈ 2 hours, against
      < 5 s: a >1000× speedup. That isn't "C# was too slow". It's almost certainly the
      acceleration structure (parry3d uses a BVH) plus rayon parallelism, compared with
      what was likely brute force. Say what actually made it fast; it's more impressive,
      and Ju (geometry processing) will notice.
- [ ] "points in ℝ³ with metadata" undersells splats. They're anisotropic Gaussians, and
      you presumably mapped their centers. Say so.
- [ ] "our approach": make clear what was *yours*.
- [ ] Cut "With a proper geometrical, artificial intelligence, and geospatial background,
      I am prepared to pursue a PhD." It overclaims, especially "geospatial".
- [ ] "presented at an Office of Naval Research meeting": say by whom, if it helps.

## Paragraph 4: Jacobs (TTE + SimLBR). ORIGINAL DRAFT, NEXT TO REWRITE

Problems in the current text (details in `critique.md` and `papers.md`):
- [ ] The TTE summary leaves out the global semantic tokens, half the contribution.
- [ ] `a_loc` is used without being defined. It's the softmax over semantic tokens
      (TTE Eq. 3), so "an addition to a_loc" breaks the distribution. **Cut the proposal.**
- [ ] `\mathbf{g(t)}`: don't bold function names. Moot once the proposal is cut.
- [ ] The timestamp "hitch" is raised and dropped, so it reads as a dead end. Cut it, or
      keep only "I read through the TTE code to see how X works", and only if true.
- [ ] "SatClip" → "SatCLIP". "TTE" is used before it's defined.
- [ ] "after seeing the word 'manifold' printed": sounds like your interest came from a keyword. Cut.
- [ ] "I see the two sides of the argument. Train for real … or fake …": wrong framing.
      Manifold Mixup is a general regularizer, not a fake-detection method, and SimLBR
      argues one side.
- [ ] "Manifold Mixup … was harder to follow than SimLBR's": admitting difficulty isn't
      an insight. Cut.
- [ ] "not explicitly for detecting image classification" doesn't parse.
- [ ] "smooth manifold problem mentioned at the end of section 5.5": it's in the
      **middle** of Sec. 5.5 (the DINOv2 paragraph). Point to the DINOv2 result instead.

**Suggested shape for the rewrite** (use your own words, and only what's true):

> *Tessellating the Earth* replaces fixed spherical bases with Voronoi sites that move
> during training, and I was struck that they gather along coastlines without being told
> to. The paper names time as an open direction, and one of its learned tokens represents
> snow cover, something that changes with the seasons. That made me curious how a location
> encoder should represent places that change. In *SimLBR*, I noticed that latent blending
> worked with DINOv3 but not DINOv2, and the authors suspect the shape of the embedding
> space. I'd like to understand that kind of question, and it's where my manifolds
> coursework and my ML experience meet.

Supporting facts: coastline migration (TTE Fig. 1, Sec. 4), snow & ice token (TTE
Fig. 3a), time as future work (TTE Sec. 5), DINOv2 vs DINOv3 (SimLBR Table 5, Sec. 5.5).

## Paragraph 5: Ju (VHS, Persistence-guided to come). REWRITTEN, NEARLY DONE

The current text (third version) is accurate. Remaining fixes:
- [ ] "computationaly" → "computationally"
- [ ] "two-dimension persistence for thresholds and radius values" →
      "two-parameter (or two-dimensional) persistence over intensity threshold and radius"
- [ ] "pseudo-voids, a void that appears…" has a singular/plural mismatch. Use
      "pseudo-voids, cavities that only become voids when the shape is thickened,"
- [ ] "in Spring of 2027" → "in Spring 2027"
- [ ] "independent studies in Topology and Manifolds": lowercase unless they're formal
      course titles. Add "smooth" only if that's what it was.
- [ ] Consider leading with the paper instead of "I am also inspired by the work in Dr. Ju's lab."
- [ ] **Add the Persistence-guided part** (you plan to write this next). Keep it at the
      same level: what it does, one detail, one connection.
  - What it does: lets the user prescribe exactly how many components, handles and voids
    a shape keeps, using persistence to decide which features to remove by cutting or
    filling (abstract, Sec. 4).
  - **Easy, accurate link to VHS:** both papers name the geometric quality of the repairs
    as a limitation. VHS Sec. 6: repairs "might not be the most geometrically appealing".
    Rong & Ju Sec. 8: cuts and fills "often have a non-smooth appearance".
  - Keep the last sentence ("I want to learn how topological tools can make real, noisy
    scans usable") as the closer.
- [ ] Delete the commented-out old Ju paragraph from the `.tex`.

## Paragraph 6: Closing. NOT REVISED

- [ ] Generic phrases to replace: "vibrant program", "cutting edge", "countless courses",
      "international prominence", "convergence between my goals and the strengths".
- [ ] Replace with one specific sentence per advisor about what you'd work on.
- [ ] Verify the course names (Computational Geometry, Computer Vision, Large Language
      Models) against WashU's actual catalog, or cut the list.
- [ ] "research at a university or running my own company" reads as undecided. Pick one,
      or say why the PhD serves both.
- [ ] Drop "Sincerely, Rowan". A statement of purpose isn't a letter.

## Formatting

- [ ] Check whether WashU wants citations or a references page in the SoP. It's unusual
      and takes up a page.
- [ ] Remove the PointNet, YOLO, Attention and Caduceus citations if those sentences go.
      biblatex only prints cited entries, so nothing else needs to change.
