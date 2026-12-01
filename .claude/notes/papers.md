# Paper Notes

Notes on the five PDFs in `papers/`, checked against the text during the session.
Section, figure, table and page references are given so claims can be checked again.

---

## Manifold Mixup (Verma et al., ICML 2019)

`papers/Manifold_Mixup.pdf`, arXiv 1806.05236v7. BibTeX key: `verma2019manifoldmixup`.

- **Authors:** Verma, Lamb, Beckham, Najafi, Mitliagkas, **Courville**, Lopez-Paz, Bengio.
  SimLBR's reference [46] leaves Courville out; the bib entry includes him.
- **Idea:** train on interpolations of *hidden states* at a randomly chosen layer of the
  network being trained, with labels mixed by the same λ:
  ℓ(f(Mix_λ(h_i, h_j)), Mix_λ(y_i, y_j)), λ ~ Beta(α, α).
- **Goal:** smoother decision boundaries and *flatter* class-conditional representations.
- **Theorem 1 (Sec. 3.1):** if dim(H) ≥ d − 1 (d = number of classes), the Manifold
  Mixup loss can reach 0, and the minimizer f\* is linear. The proof constructs A, H, b with
  AᵀH + b1_dᵀ = I_{d×d}. (Derivation in `technical-qa.md`.)
- **Corollary 1:** if dim(H) > d − 1, each class's representations lie on a
  (dim(H) − d + 1)-dimensional subspace. In the extreme dim(H) = d − 1, each class
  collapses to a point. This is the "flattening".
- **Sec. 3.2 (MNIST SVD):** only Manifold Mixup reduces the sum of the non-top singular
  values (40.98, against 66.89–78.67 for the other regularizers).
- **Notation slip in the proof:** it says "the ζᵢ-th *column* of H" but writes H_{ζᵢ,:}
  (row notation). It should be H_{:,ζᵢ}.

## SimLBR (Dhakal, Khanal, Sastry, Arndt, Ambrozio Dias, Lunga, Jacobs, 2026). Jacobs lab

`papers/SimLBR.pdf`, arXiv 2602.20412. BibTeX key: `dhakal2026simlbr`. WashU and Oak Ridge National Laboratory.

- **Thesis:** learn a tight boundary around **real** images and treat "fake" as the sink
  class. Prior detectors do the reverse: they overfit to generator fingerprints, so unseen
  fakes get absorbed as "real" (Sec. 1, 2.1).
- **Latent Blending Regularization (Sec. 4.2):** take a real image, randomly label it
  fake, and if so replace its embedding with L = α·I(R) + (1−α)·I(F),
  α ~ U(0.5, B), B = 0.8. Any blend counts as fake (a **hard** label). A 2-layer MLP is
  trained with BCE on **frozen DINOv3** embeddings. Training takes about 3 minutes on one
  H100 after precomputing embeddings.
- **Metrics they introduce (Sec. 2.2–2.3):** Reliability = (μ_acc − 50) / σ_acc, which is
  Sharpe-ratio style, and the worst-case estimate (minimum accuracy across generators).
- **Results:** GenImage mean 94.54 (Table 1). AIGC mean 88.40, 3rd highest but with the
  lowest std (Table 2). Chameleon 84.33 / 85.57, up to +25 accuracy and +70 recall over
  prior work (Table 3).
- **The manifold issue: DINOv2 vs DINOv3 (Table 5, Sec. 5.5, *middle* of the section):**
  - DINOv2: LBR **does not help**. Mean accuracy 68.92 → 68.51, mean fake recall
    45.71 → 42.95. Chameleon-SD fake accuracy *drops* from 60.73 to 39.23. Only std and
    reliability improve slightly.
  - DINOv3: big gains. Mean accuracy 78.05 → 88.26, recall 58.88 → 84.72, worst case
    59.65 → 84.33.
  - The authors' explanation, quoted: "This setting assumes a geometrically smooth
    manifold, where such an interpolation operation yields a smooth change lying on the
    valid embedding manifold… We hypothesize that this behavior is related to limitations
    in the manifold structure of weaker embedding models [17, 22, 24]." It's **untested**.
  - Confounds: DINOv2 and DINOv3 differ in data, scale and objectives, and DINOv3 is
    already about 9 points ahead without LBR. There's no RSFake run for DINOv2.
- **Sec. 4.1 positioning:** "While prior works have explored image blending to increase
  artifact diversity, our approach is fundamentally different in motivation and
  formulation [36, 46]." [36] is Self-Blended Images; [46] is Manifold Mixup. Their stated
  difference, latent vs pixel blending, separates them from SBI and input mixup [51] but
  **not** from Manifold Mixup, which already blends in latent space.
- **Supp. Sec. 11:** a one-class SVM on real DINOv3 features does much worse. Modeling the
  real manifold alone isn't enough, because photorealistic fakes' latents lie close to real ones.
- **Conclusion limitation:** assumes the real-image distribution stays stable across domains.

### SimLBR vs Manifold Mixup (worked out in discussion)

| | Manifold Mixup | SimLBR |
|---|---|---|
| Labels | Soft: Mix_λ(y_i, y_j) | Hard: any blend is labeled fake |
| Pairs | Any two examples | Real × fake only |
| Coefficient | λ ~ Beta(α, α), symmetric | α ~ U(0.5, 0.8), mostly real |
| Where | A random hidden layer of the network being trained | Final embedding of a **frozen** backbone |
| Goal | Smooth boundaries, flatten class manifolds | A tight boundary around real; fake as the sink class |

Key insight (Claude's reading, not the paper's): Manifold Mixup's theory describes the
network *reshaping* its representations. SimLBR's backbone is frozen, so whether a blend
is meaningful depends entirely on the pretrained geometry. That makes the DINOv2 failure
unsurprising. The hard label also pushes toward the *opposite* of Manifold Mixup's
smoothness.

## Tessellating the Earth (Cher, Iqbal, Xing, Wei, Jacobs, 2026). Jacobs lab

`papers/TTE.pdf`, arXiv 2606.27514. BibTeX key: `cher2026tessellating`.

- **Idea:** a location encoder (lat/lon → embedding) built from **learnable Spherical
  Voronoi partitions** (from Di Sario et al.) instead of fixed bases like spherical
  harmonics, which spend capacity uniformly, including on the ~71% that is ocean.
- **Soft assignment (Eq. 1):** w_k(x) = softmax over k of τ_k (s_k · x). Location
  embedding f(x) = Σ w_k(x) e_k (Eq. 2). K = 4096 sites, 384-dim embeddings, then a
  residual MLP to 512 dims. Sites start on a Fibonacci lattice over land.
- **Global semantic tokens (Sec. 3.2):** R = 64 learnable 512-dim tokens.
  **a_loc = softmax((W_loc f(x) + b_loc) / T_loc)** (Eq. 3), a *probability distribution
  over tokens*. z_loc = Σ a_loc,r · r_r. The image path uses a fixed T_img = 0.05, giving
  nearly one-hot attention. The final embedding is LayerNorm((1−α)·W f(x) + α·z_loc), α = 0.5.
- **Losses:** L = L_con + λ_recon·L_recon + λ_align·L_align (Eq. 8), with λ_recon = 100 and
  λ_align = 0.1. The paper's reason: "The high reconstruction weight ensures strong semantic
  association, while the lower alignment weight allows location attention to deviate when
  geographically appropriate." **The weights are never swept**; the ablations only remove
  whole losses.
- **Ablations (Sec. 4.2, Fig. 6):** fixed sites is the largest drop (−12.9% cls, −0.125 reg),
  so site migration is critical. w/o tokens: −3.7% cls. "Removing individual losses produces
  smaller drops." w/o L_align hurts classification more than regression; w/o L_recon is the
  smallest drop overall, mainly EcoRegion (−1.7) and Housing (−0.033). So **each loss helps
  different tasks**. Sites saturate at 4,096; tokens peak at R = 64.
- **Appendix Table 1:** coordinate conditioning improves EcoRegion (+2.5) and California
  Housing (+0.112) but hurts Biome (−6.1), Country (−3.8) and Elevation (−0.172); the
  classification average falls from 80.0 to 77.2. The average hides a variant that's better
  on two tasks (the lexicase point; see `technical-qa.md` Q6). Initializing sites from
  SatCLIP or RANGE clusters makes almost no difference. 3D (off-sphere) sites are slightly worse.
- **Image encoder:** MoCo-pretrained **ViT-L/16, frozen**, pretrained on SSL4EO-S12
  (ref. 47, described as "multi-temporal"). Trained on Sentinel-2 using the SatCLIP protocol.
- **Results (Table 1):** best average classification (80.0) and regression R² (0.777)
  among parametric encoders. Best iNaturalist-2018 geographic prior.
- **Memorable details:** sites migrate to coastlines and ecological boundaries, often
  offshore (Fig. 1, Sec. 4). Learned tokens include snow & ice, arid, rocky and coastal
  (Fig. 3); **snow & ice is seasonal**.
- **Future work (Sec. 5):** "TTE currently trains on Sentinel-2 imagery without
  conditioning on time. Integrating multi-temporal observations would enable temporal
  knowledge accumulation…" The California Housing weakness is blamed on the temporal
  mismatch between 1990 census data and current imagery.
- Code: github.com/mvrl/TTE

## VHS (Chambers, Ju, Letscher, Schreiber, Zeng, Computational Geometry 2025). Ju lab

`papers/VHS.pdf`. BibTeX key: `chambers2025vhs`. Code: github.com/davidletscher/VHS

- **What it does:** a C++ package that de-noises **voxelized plant-root shapes** so that
  curve skeletons computed afterwards (VoxelCore + Erosion Thickness, or Giaroots) are
  topologically and geometrically useful. It cleans the shape *before* skeletonization.
- **Core / shape / neighborhood:** C ⊆ S ⊆ N, with the goal C ⊆ X ⊆ N and
  βₚ(X) = βₚ(C ↪ N) (Sec. 2.3, 3.1). Thresholds t_C, t_S, t_N and a radius r (Sec. 5).
- **Filtration with times 0/1/2** for C, S, N; it finds classes dying on entering N and
  uses the reduction to recover the cut and fill chains (Sec. 4.2). It uses PHAT.
- **Pseudo-voids (Sec. 3.3, 4.1):** partial cavities in the stem with punctures. They
  aren't true voids, so homological simplification can't see them. Formally, they're a
  birth in H₂ under the **distance (thickening) filtration** Y_r = ∪ B_r(x). They're found
  by a watershed "inflation" and filled in a **separate preprocessing step**. They come
  from damage during root harvesting, cleaning and drying (Sec. 5). Removing them removed
  an extra 17% of topological errors.
- **Key quote (Sec. 5, opening):** "Ideally we would use two-dimension persistence in
  threshold and radius to detect and repair noise in both the intensity and spatial
  domains, but such an approach is not computationally feasible. Our methods, in essence,
  allow us to work on a particular diagonal of the two-dimensional persistence filtration."
- **Practical (Sec. 4.4):** sliding windows, with single-voxel fixes first.
- **Future work (Sec. 6):** parallelizing candidate generation, cheaper validation,
  discrete Morse theory, and **repairs that are "deliberately small, but they might not be
  the most geometrically appealing"** (thin bridges where thick ones would fit better).

## Persistence-guided Prescribed Topological Simplification (Rong & Ju, TOG / SIGGRAPH 2026). Ju lab

`papers/Persistence-guided.pdf`. BibTeX key: `rong2026persistence`. DOI 10.1145/3811384.

- **What it does:** simplify a 3D shape's topology to a **user-prescribed** number of
  components, handles and voids (target Betti numbers), while making minimal geometric
  changes. Persistence decides which features to remove, by **cutting or filling**.
- **Three steps (Sec. 4):** (1) build a filtration whose "shape complex" approximates S;
  (2) **filtration simplification**: remove all but the top-b_k persistence active p-pairs;
  (3) extract a manifold mesh (Marching Tets / Cubes / Pyramids, Sec. 6).
- **Definitions (Sec. 3.2, 5.1):** p-pairs come from the filter π (cell order). The time
  function f is non-decreasing in π; persistence = f(d) − f(b). The shape complex is
  X_f = {f < 0}. **Active** pair: f(b) < 0 < f(d). **Major:** top b_k persistence among
  active k-pairs. **Assumes X has trivial topology.** Uses shape/background duality
  (Sec. 3.3).
- **Contributions:** candidate cuts and fills that remove only low-persistence features
  (Prop. 5.1: m disjoint candidates remove exactly m features); optimal selection as a
  **weighted independent set on a bipartite graph**, solved by graph-cut in polynomial
  time (the earlier formulation, Node-Weighted Steiner Tree in Zeng et al. 2020, is
  NP-hard); and an iterative framework.
- **Versus core/neighborhood methods (Sec. 1, 2.1, 7):** those "place the burden on the user
  to find a suitable pair of core and neighborhood". **VHS is cited by name** here: the
  introduction lists "[Chambers et al. 2025; Zeng et al. 2020]" among methods that are
  "cumbersome to control" because they require the user to "provide additional shapes".
  This is why the statement can safely say Rong & Ju replace VHS's core and neighborhood.
- **Results:** 100% success on 1500+ target topologies (Enzyme, Root) and on 310 noisy
  Thingi10K shapes. Usually a single iteration.
- **Runtime (Table 1):** dominated by Step 2, and within it by PHAT. Root: 34.9M cells,
  Step 2 takes 1600 s, of which PHAT is 1448 s. Roughly linear in complex size (Fig. 17).
- **Limitations / future work (Sec. 8):**
  - Persistent homology is costly. "A possible solution is to apply our method to a
    partial filtration constructed from an 'envelope' around the input shape, similar to
    [Zeng et al. 2020]."
  - **Cuts and fills "often have a non-smooth appearance"**; possible fix: grid refinement.
    → **Same weakness VHS names** (geometric quality of repairs). An easy, accurate link
    between the two papers.
  - Extending to simplifying all features (function simplification); combining with
    surface reconstruction.

## Floating No More / ORG (Man, Sheng, Zhang, Gui, Wang, CVPR 2025; arXiv 2407.18914). Yu-Xiong Wang lab (UIUC)

UIUC authors: Yunze Man (first author, student), Liang-Yan Gui, Yu-Xiong Wang. Read from
the arXiv v1 PDF in `papers/Floating_No_More.pdf` (page numbers below are that PDF's).

- **What it does:** from one image, predicts two dense per-pixel fields with a PVTv2-b3
  encoder and SegFormer-style decoder: (1) **pixel height** for the front *and* back
  surface (pixel distance from an object point to its vertical projection on the ground,
  from Sheng et al. 2022) and (2) a **perspective field** (latitude + up-vector, from Jin et
  al. 2022). Camera FoV, pitch and roll come from grid-searching camera parameters against
  the predicted perspective field (Sec. 3.3, p. 4). Plain ℓ2 regression; up-vector angles as
  (sin, cos).
- **Name:** abstract and Fig. 1 say "Object Reconstruction with Ground"; Sec. 1 says "with
  the Ground". The abstract calls ORG a "task", Sec. 1 a "formulation".
- **Reprojection (Sec. 3.3, Fig. 4, Eqs. 2–5, p. 5):** gravity-aligned frame centered on
  the camera. Constraint 1: every ground point has the same Z, set to 1 "without loss of
  generality … to obtain a scale-invariant 3D point cloud". So in effect the unit of length is
  the camera's height above the ground. Constraint 2: an object point and its ground foot point share
  X, Y, which gives the depth d = Xn/X = Yn/Y (Eq. 5 combines the two for numerical
  robustness).
- **Scale stays ambiguous.** Supp. A: reconstructions "preserve the 3D geometry … but are
  scale-ambiguous"; for evaluation they apply a linear scale following LeReS. The ground
  constraint fixes orientation (gravity), contact (no floating) and a *conventional* unit.
  It does not recover metric scale.
- **Results:** Table 4: best on AbsRel/δ1/LSIV/CD with their own camera estimate
  (AbsRel 19.1, LSIV 0.93). Table 3 ablation: pixel height + perspective field beats depth or
  off-the-shelf camera (LSIV 1.25 → 0.81). Table 2: gains grow with pitch diversity
  (−0.02 / −0.09 / −0.27 LSIV).
- **Limitations (Supp. C):** the front/back two-surface model is weak for intricate shapes,
  especially back surfaces. Geometry only, no color or texture. Future work: use ORG geometry
  as a prior for inpainting.
- **Training data:** 3.36M renders of Objaverse objects, 6 random camera setups per object,
  ground at z = 0, a CUDA ray tracer for front and back pixel height (Sec. 4.1, Supp. A).
- **Tie-in to ICT:** see `statement-status.md` (UIUC section). It's the same ambiguity, but
  ORG is single-image and object-level; don't claim it would have solved the ICT alignment.

## ROVIS: Robust Online Video Instance Segmentation with Track Queries (Zhan, McKee, Lazebnik, arXiv 2211.09108, 2022). Lazebnik lab (UIUC)

arXiv v1 only in `papers/Robust_Online_Seg.pdf`; check whether it was later published.

- **What it does:** online video instance segmentation (detect + segment + track every
  instance, fully supervised). Mask2Former per frame, plus TrackFormer-style **track
  queries**: decoder output embeddings for detected objects are fed into the next frame's
  decoder alongside the static queries. The mask is *re-predicted* each frame from the
  carried embedding, not warped from the previous mask. A disappeared object → that query
  predicts "background" (Fig. 1, Sec. 3.1).
- **Task caveat:** VIS is not label propagation. Label propagation (closer to semi-supervised
  VOS) starts from given annotations and carries them forward. ROVIS gets no first-frame
  masks. Don't say ROVIS propagates labels; say it carries *object identity* forward.
- **Training (Sec. 3.2):** pairs of frames x0, x1 sampled within ±15 (UVO) / ±5 (others);
  x1 can come *before* x0, so it also trains on reversed motion. Loss Eq. 1 with fixed λcls = 2,
  λmask = 5 (from Mask2Former). Track-query augmentation: drop a track query with
  pFN = 0.2 (simulates a missed detection), add a background query as a false-positive track
  with pFP = 0.2 (simulates termination/occlusion). Removing FP aug ≈ −3 AP, FN aug ≈ −2 AP on OVIS.
- **Inference (Sec. 3.3):** keep a lost track for Δt = 9 frames before deleting it, so IDs
  survive short occlusions. NMS because two track queries can latch onto the same object
  (−2 AP on OVIS without it).
- **Stated weakness (Sec. 4.2, YouTube-VIS discussion, p. 7):** tracking-by-detection
  methods (IDOL, MinVIS) are "potentially less vulnerable than track queries to
  propagation of errors from previous frames." ROVIS is slightly behind them on YouTube-VIS
  (45.5 vs 46.4 / 47.4 AP).
- **Results:** OVIS R50 30.2 AP (= IDOL high-res, > MinVIS 25.0; Mask2Former+IoU baseline
  20.9). UVO R50 21.1 vs Mask2Former+IoU 18.2, IDOL 16.8. Swin-L OVIS 42.6 (high-res).
  12 fps R50 / 5 fps Swin-L on an A40. Original TrackFormer is very weak (19.8 / 8.9 AP),
  so the track-query idea needs a strong detector.
- **Mask2Former+IoU baseline:** link each new-frame mask to the previous-frame mask with the
  highest IoU. That's the simplest "propagation" baseline, and ROVIS beats it by ~9 AP on OVIS.
- **Possible tie-in (CII optical-flow label propagation):** flow warps masks pixel by pixel,
  so errors accumulate and occluded/disoccluded pixels have no correspondence. ROVIS carries
  an appearance embedding and re-segments each frame, and it handles occlusion with
  augmentations + Δt tolerance. Only use the failure modes Rowan actually saw at CII.
- **What Rowan saw at CII (2026-11-30):** drone footage of bridges, moving camera; classes
  for structural parts (deck underside, piers, pier footings at the ground). Labels **bled
  into neighboring classes** and some **disappeared**. Best match: ROVIS's disappearance
  handling (background class, Δt = 9, pFN/pFP augmentation, static queries pick up new
  objects), because flow can only move existing labels and can't recover or start one.
  Bleeding ↔ ROVIS re-segments each frame, so boundary errors don't accumulate.
- **Flow method (confirmed):** Lucas–Kanade, from an abandoned MATLAB class project by a
  student; Rowan fixed its C++ errors. Labels failed because LK didn't track the motion.
  LK assumes small motion between frames and enough texture inside each window. Drone
  footage of plain concrete breaks both, and windows that straddle a pier edge mix two
  motions (→ bleeding). **Plain (single-scale) LK, not pyramidal** (confirmed; Rowan didn't
  know pyramidal LK existed then). So large inter-frame motion is a strong candidate cause.
  Don't imply in the statement that plain LK was chosen over pyramidal on purpose.
- **Matching ROVIS detail:** training pairs are sampled up to ±15 frames apart (UVO), even in
  reverse (Sec. 3.2), and no motion estimate is used at all. Large motion is what breaks LK.

## RenGen: Generating Images with as Many Tokens as the Scene Needs (Khosla, Mahajan, Sakalli, Hoiem, Forsyth, Schwing, arXiv 2611.33109, 23 Nov 2026). UIUC

`papers/RenGen.pdf` (18 pages, 96 MB; extract with pdftotext, don't render). Last author
**Alex Schwing**; Hoiem and Forsyth also on it. Builds on the Khosla/Hoiem/Schwing region-encoder
line (REN [19], RELOCATE [20], T-REN [22], RVLM [21]). Ref [38], "Region-based representations
revisited", has **Yu-Xiong Wang** as a co-author with Hoiem (small fact, useful in a Wang interview).

- **What it does:** a latent diffusion model whose tokens are **regions**, not a fixed grid of
  16×16 patches. Simple images get few tokens, busy ones many. Fewer tokens → simpler scene,
  not worse quality. gFID 1.34 with 88 tokens on average (RAEv2: 1.06 with 256), 2.5× lower
  latency, 2.6× fewer TFLOPs. The savings "come entirely from the shorter token sequence" (Sec. 4.4).
- **Region encoder (Sec. 3.1):** Felzenszwalb–Huttenlocher (FH) segmentation (k = 100, σ = 0.8,
  min 32 px), snapped to the patch grid. Patch ownership: smallest segment covering ≥ 25% of the
  patch, else the largest. Frozen **DINOv3** ViT-L/16 features (7 layers) pooled per region by
  cross-attention. 88 regions per image on average (5th/95th pct 34/151).
- **Key fix (Sec. 4.2, Table 1):** pooled tokens forget *where* their region was. REN adds no
  positional encoding and its regions overlap; DINOv3 encodes position only via RoPE inside
  attention. Fix: add **random Fourier positional embeddings** to patch features *before*
  pooling. An explicit mask code reconstructs as well but hurts generation (gFID 3.10 vs 1.34),
  because the DiT must then generate precise mask codes.
- **Decoder (Sec. 3.2):** one query per output 16×16 patch, carrying Fourier features of the same
  random directions; cross-attends to the region tokens. Output resolution is independent of the
  token count, so one model decodes 256 and 512 (Table 4).
- **Point-anchored DiT (Sec. 3.4, 4.3, Fig. 4, Table 2):** P anchor points, uniform + 3 Lloyd
  iterations. Each anchor owns its **Voronoi cell**; the frozen encoder pools within each cell to
  give one target token per anchor. The anchor is the token's 2D RoPE position. The generator
  infers each region's shape, size and content from the point. Alternatives were worse: unordered
  set (gFID 6.32), borrowed train layout (1.02 but memorized; val layout 3.60), separate layout DiT
  (2.47 and ~2× slower), joint layout (2.29).
- **Detail worth quoting (Sec. 4.3):** the autoencoder is trained only on FH segments but
  reconstructs almost as well from Voronoi cells of random points (rFID 0.332 vs 0.320; SLIC 0.323).
  A content-blind partition is good enough, so no layout has to be generated.
- **Complexity buckets (Sec. 4.1, Fig. 5):** tokens 134 → 46 across four buckets, gFID flat
  (6.37–6.06), time 2.4× lower. BudgetPix degrades 11.06 → 22.82 under the same protocol.
  Generated FH region count correlates with P (Spearman ρ = 0.94).
- **Appendix A (training-free controls):** add anchors to refine a 32-token preview; transplant
  objects by swapping tokens; move content by moving anchors (even sub-patch 5% shifts); inpaint
  by regenerating tokens in some cells; blend objects by interpolating tokens (most change for
  α ≈ 0.35–0.65).
- **Limitations (Appendix F):** still behind the best patch model's gFID; "at very low token
  counts, thin structures and small objects can be lost"; "edits follow the cells of their anchor
  points rather than exact object outlines"; only class-conditional ImageNet; text-to-image is
  next. Future work (Sec. 5): text-to-image, multi-resolution/aspect-ratio decoding, layout
  editing, resizing/rotating objects.

### What a DiT is

**DiT = Diffusion Transformer** (Peebles & Xie, ICCV 2023, RenGen ref [33]). A diffusion model
whose denoising network is a **transformer** instead of the older convolutional U-Net.

- **Diffusion in one line:** training corrupts data with noise; the network learns to undo it.
  To generate, start from pure noise and denoise step by step.
- **Latent:** DiTs usually don't work on pixels. An autoencoder turns the image into a latent,
  the DiT generates in that latent space, and the decoder turns the result into pixels.
- **Tokens:** a standard DiT cuts the latent into a fixed grid of patches (256 tokens for a
  256×256 image with 16×16 patches) and treats them like words in a sentence. Each step, the
  noisy tokens plus the timestep and class label go in; the transformer predicts how to remove
  the noise. Self-attention lets every token look at every other token.
- **Why token count matters:** attention cost grows with the square of the number of tokens,
  and the DiT runs once per denoising step (50 steps here). Fewer tokens → much cheaper. That's
  RenGen's whole efficiency argument: 88 tokens instead of 256.
- **RenGen's DiT specifically:** RAE's DiT^DH-XL (28 blocks + a wide, shallow "DDT" head,
  876.5M parameters). Inputs: a variable-length *set* of P region tokens, no patch grid; each
  token's only position is its anchor point via 2D RoPE; timestep, class and P enter as extra
  in-context tokens. Trained with **flow matching**: x_t = (1 − t)x + tε (t = 0 clean, t = 1
  pure noise), the network predicts the clean x and the loss is on the implied velocity.
  Sampling: 50 Euler steps from noise, with internal guidance (no CFG).
- Quick contrast for an interview: a **patch** DiT only has to decide *what* goes in each fixed
  grid cell; RenGen's DiT also has to decide *where* each region's boundaries are, which is why
  the anchor-point design matters.

### Idea for a lab paragraph (2026-12-01, not yet written)

Use the **ICT splat-to-face mapping** for step 3. It's the one ICT piece not already used: the
Wang paragraph uses the ICT alignment, and the Lazebnik paragraph uses CII.

- **Connection:** each of the ~7M splats was assigned to the mesh face holding its closest point.
  That partitions space into regions owned by each face (a Voronoi partition with triangles as
  sites), and each face's physics applied to its splats. RenGen builds its DiT targets the same way:
  each anchor point owns its Voronoi cell and pools the features inside (Sec. 3.4, Fig. 4).
- **Step 2 detail:** Sec. 4.3: trained only on FH segments, the autoencoder reconstructs almost as
  well from Voronoi cells of random points (rFID 0.332 vs 0.320). A content-blind, nearest-point
  partition is good enough, which is why RenGen needn't generate a layout. Nearest-face assignment
  is content-blind the same way.
- **Step 4 curiosity:** Appendix F says edits follow anchor cells, not object outlines, and thin
  structures can be lost at low token counts. Question: when is a nearest-point partition good
  enough, and when must it follow object boundaries?
- **Open question for Rowan:** did nearest-face assignment ever put splats on the wrong surface
  (thin railings/poles, corners where surfaces meet, "floater" splats far from any face)? If yes,
  that's a concrete step-3 detail matching RenGen's limitation. If no, keep step 3 at the
  structural parallel and don't invent a failure.
- **Rough shape for step 3 (Rowan to rephrase):** "At ICT, I gave each splat the physics of its
  closest mesh face, which divides space into regions owned by each face, much like RenGen's
  Voronoi cells around anchor points."
- **Avoid:** saying RenGen works in 3D or would help with splats (it's 2D, class-conditional
  ImageNet only). Riskier alternative: splats are themselves "as many primitives as the scene
  needs" (3DGS densifies where there's detail), but Rowan didn't train the splats (Polycam / iTwin
  Capture did), so only use it if uneven splat density was actually seen in the data.
- **5-minute interview test:** how FH places boundaries; what Lloyd's algorithm does to the anchors
  (spreads them evenly); why pooling DINOv3 features loses position and how Fourier embeddings
  before pooling fix it (Sec. 4.2); what a DiT is (above).
