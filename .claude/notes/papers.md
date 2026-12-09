# Paper Notes

Notes on the PDFs in `papers/`, checked against the text during the session.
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
  partition is good enough, which is why RenGen needn't generate a layout. (Correction 2026-12-01:
  nearest-face assignment is *not* content-blind. Its sites are the mesh faces, i.e. the scene's
  own surfaces, so the partition follows object boundaries by construction. That's a contrast
  with RenGen, not a parallel.)
- **Step 4 curiosity:** Appendix F says edits follow anchor cells, not object outlines, and thin
  structures can be lost at low token counts. Question: when is a nearest-point partition good
  enough, and when must it follow object boundaries?
- **Step 4 worked out (2026-12-01):** the key distinction is whether the partition is only a
  container or is itself what you act on. In reconstruction the cell is a container: each token
  carries position via Fourier embeddings (Sec. 4.2), and decoder queries "gather detail from the
  regions that cover it, regardless of their number or layout" (Sec. 1), so blind cells work. In
  editing the cell becomes the unit you act on ("The edited region is simply a set of tokens
  selected by their anchor points", App. A.2), and "Edits follow the cells of their anchor points
  rather than exact object outlines" (App. F). The ICT assignment was the second kind (a hard
  label: each splat takes one face's physics), so it had to follow real surfaces. **Caution:**
  App. F frames "thin structures and small objects can be lost" as a token-count trade-off
  ("inherent to any compressed latent"), not a cell-boundary issue. Don't attribute it to the
  Voronoi cells.
- **Answered 2026-12-01: no misassignments.** With the aligned iTwin Capture splats and mesh, no
  splat went to the wrong face. Keep step 3 to the structural parallel; don't invent a failure.
  Possible framing: at ICT the sites *were* the geometry (faces), and it worked cleanly; RenGen's
  sites are content-blind points, yet Sec. 4.3 shows they work almost as well as real segments.
  That contrast leads into the step-4 question. Credit the aligned data: the splats and mesh came
  from one iTwin Capture reconstruction.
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

## Generative Blocks World: Moving Things Around in Pictures (Vavilala, Jain, Vasanth, Forsyth, Bhattad; ICLR 2026; arXiv 2506.20703v2, 20 Mar 2026). UIUC, target: **Forsyth**

`papers/Generative_Blocks_World.pdf` (34 pages, 41 MB; extract with pdftotext). Bib key
`vavilala2026blocksworld` (in `uiuc/references.bib`). Forsyth's own group: Vavilala, Jain and Vasanth
are UIUC; Bhattad (last author) is a former Forsyth student, now at Johns Hopkins. Forsyth is the senior
UIUC author. It builds on Vavilala & Forsyth's *Convex Decomposition of Indoor Scenes* (CDIS, 2023) and
its ensembling follow-up (Vavilala et al. 2025a). Main text is 10 pages; the rest is appendix.

- **What it does (Abstract, Fig. 2):** an image editor where you edit the *3D scene*, not pixels.
  (1) Fit a small set of convex 3D primitives to an image. (2) Move, scale or delete primitives, or move
  the camera. (3) Render the edited primitives to a depth map. (4) A pretrained depth-conditioned FLUX
  model (rectified flow, **no fine-tuning**) generates the new image, guided by a "texture hint" so
  objects keep their look.
- **Why explicit 3D (Sec. 1):** three properties a 2D editor can't guarantee: *shape constancy*
  (a moved object is seen from a new aspect and shrinks/grows with distance), *contact consistency*
  ("A user who moves (say) a tin on a table generally expects the tin to remain in contact with the
  table"), *shape completion* (hidden backs of objects).
- **The four properties of primitives (Sec. 1, Sec. 5):** *selectable*; *object-linked* ("a
  segmentation by primitives is close to a segmentation by objects", "our primitives respect object
  boundaries rather well"); *accurate* (depth from primitives is close to the real depth); *variable
  scale* (same scene with K = 4 … 72 primitives, coarse or fine edits).
- **Primitives (Sec. 3.1):** CVXNet-style convex polytopes, each the intersection of **12 half-spaces**
  (A.1; more faces and no symmetry fit better than cuboids). Half-plane H_h(x) = n_h·x + d_h. A convex
  shape's SDF is the max over its planes; they use a smooth **LogSumExp** instead so it's
  differentiable, then a sigmoid turns SDF into an inside/outside indicator. δ = smoothness, σ =
  sharpness.
- **Fitting:** ResNet-18 (RGB-D input) + 3 FC layers predicts primitive parameters, then gradient
  refinement at test time. **No ground-truth primitives exist**, so supervision is a depth map
  (DepthAnythingv2 on 1.8M LAION images, lifted to a point cloud with the pinhole model, A.1); the loss
  asks primitives to classify 3D samples near the depth surface correctly. **A separate network per K**
  (Sec. 3.1: "the SOTA of primitive prediction requires a different trained model for each primitive
  count K"); the 2025a ensembling can pick K automatically.
- **Accuracy (Table 2):** depth AbsRel 0.0376 at K = 4 → 0.0194 at K = 60; flat after 60 ("bias-variance
  problems fitting more than 60 primitives").
- **Texture hint (Sec. 3.3, Algorithms 1–2):** every pixel knows which primitive it hit (`convex_map`)
  and its 3D point. For each pixel in the new view, undo that primitive's edit, then find the **nearest
  3D point of the same primitive** in the original view; keep it only within `max_distance` = 0.005;
  confidence = 1 − d/d_max. Copy that pixel's colour → hint image. Key sentence: "if a primitive moves,
  its texture moves with it." **Exact mechanism (checked 2026-12-04 against Algorithms 1–2, App.
  p. 26–27):**
  1. Each view has a point cloud with **one 3D point per pixel**: where that pixel's ray hits a primitive
     (Sec. 3.3, "point clouds at the ray-primitive intersection points"). Rendered from the primitives,
     *not* the depth-lifted training cloud of App. A.1.
  2. For each pixel of primitive p in the edited view: take its 3D point, apply `ApplyTransform` (the
     *inverse* edit: translation, Y rotation, scale), then a **brute-force nearest-neighbour search in
     ℝ³** over p's points in the original view.
  3. If d ≤ d_max = 0.005, store the nearest point's **pixel coordinates** (y₁*, x₁*) in the
     correspondence map R, confidence W = 1 − d/d_max.
  4. Algorithm 2 **bilinearly samples the original image** at those pixel coordinates to fill the hint;
     correspondences with confidence < 0.1 are skipped.
  So: "nearest" is measured between **3D points**; the **colour** comes from the original **pixel**
  that point came from. Undoing the edit before the search is why texture follows the primitive.
  Same shape as ICT (splat centre → closest face, a nearest search in 3D). Low-confidence areas (near primitive boundaries, uncovered holes) are
  dilated by 9 px and left for the generator. Holes are pre-filled by "Voronoi inpainting" (nearest
  valid pixel, KD-tree, A.2). Hint + correspondence: ~1–2 s/image; FLUX 30 steps: ~3 s on an H100.
- **Allowed edits (Algorithm 1 `ApplyTransform`):** translation, rotation **about the Y axis only**
  (one angle θ), and **one uniform scale factor**. (Interview link to the Wang paragraph's 7-vs-9
  unknowns: they use a single scale, too. Trivia only.)
- **Results:** vs LooseControl (Table 1, K = 10, 48 images, random camera moves): AbsRel 0.072 vs 0.143,
  PSNR 18.7 vs 6.65. DragBench (Table 4): the hint is what matters (PSNR 8.42 no hint → 14.24 with hint).
  Fig. 9 compares with Reve, ChatGPT and Gemini (all added a seconds hand to the clock).
- **Limitations (Sec. 5, Fig. 8):** "difficulty with some non-convex shapes (e.g. underside of a chair
  or handle of a coffee mug)"; "more primitives, or more types of primitive might help". Hints don't
  move lighting (reflections/shadows stay behind). In clutter or near image edges, fitting can
  "incorrectly merg[e] adjacent objects (bottle and paper towel)". Large rotations (50°) fail. Edits
  that contradict the prompt cause trouble (Fig. 11). No view-dependent lighting, no video.
- **Paper inconsistency to avoid quoting (Sec. 3.2):** the text says m "specifies regions where the hint
  should guide the output", but the update is x_t = (1 − m)·x_hint,t + m·x_t, so m = 1 means *ignore*
  the hint and generate. A.2 matches the formula (low-confidence pixels → synthesize new texture). If
  asked: m marks where the model generates freely.

### Possible connections for Rowan (2026-12-01; **#1 chosen 2026-12-04**)

**Outcome (2026-12-04):** #1 is in the statement, with the Fig. 8 merge as step 4. #2 (topology)
was drafted and dropped: the step 4 sentence ("homological structure on these convex primitives")
didn't hold up, since each convex primitive is contractible and has trivial homology; a hole can only
show up in the target shape or in a union of primitives. Mug handle = Sec. 5 (Discussion), not
"future work" (the paper's one future-work sentence is about correspondences inside network layers).

1. **ICT splat-to-face mapping ↔ the texture hint (strongest).** Both bind appearance to a coarse
   geometric proxy so that what happens to the proxy carries the appearance. ICT: splats (appearance)
   each take the physics of their closest mesh face (geometry/collision proxy). Blocks World: pixels
   (appearance) carry their primitive's ID, and "if a primitive moves, its texture moves with it."
   Both rest on a nearest-point search with a geometric data structure. Honest scope: the ICT mesh and
   splats came already aligned from one iTwin Capture reconstruction, and no splat went to the wrong
   face; Blocks World *fits* its proxy, and Fig. 8 shows where that fit merges objects. **Avoid:**
   proposing to speed up Algorithm 1 (pseudocode is brute force, but runtime is only 1–2 s and their
   inpainting already uses a KD-tree); claiming Blocks World uses splats or meshes (it uses depth
   maps and primitives and explicitly avoids meshes, Sec. 2).
2. **Topology ↔ the mug handle (good step 4).** Each convex primitive is contractible: no holes. A
   mug handle (a genus-1 feature) or the open space under a chair can only come from several
   primitives arranged around the gap. Ties to the topology independent study and TDA (Spring 2027,
   persistent homology). Curiosity, not a fix: how does the needed K relate to a shape's topology, and
   could topological features tell you where more primitives are needed? **Careful:** a union of
   convex pieces *can* have a hole (four boxes make a ring), so say "one primitive can't", not "primitives
   can't".
3. **RenGen follow-up (if useful as an idea, not in the statement).** Rowan's RenGen question was when
   a partition must follow objects. Blocks World's primitives are built to be "object-linked", and
   Fig. 8 shows where that fails (merged bottle and paper towel). The question carries over; the paper
   doesn't need to be cited.
- **Overlap to avoid:** "contact consistency" (tin on table) echoes ORG's ground contact. The Wang
  paragraph already uses the ICT alignment, so don't reuse alignment here.
- **5-minute interview test:** (1) a convex polytope as an intersection of half-spaces, why its SDF is
  a max over planes, why LogSumExp; (2) how primitives are fit without ground-truth primitives;
  (3) how the texture hint is built and what the confidence mask does; (4) why depth conditioning
  needs no fine-tuning while LooseControl needed LoRA (their primitive depth is accurate enough);
  (5) rectified flow in one line (same family as RenGen's flow matching).

## Re-Imagining Multimodal Instruction Tuning: A Representation View / MRT (Liu, Liang, Tang, Lee, Rabbani, Dianat, Rao, Huang, Liu, Wang, Han; ICLR 2025; arXiv 2503.00723v3). UMKC, target: **Cheng Han**

`papers/Re-Imaging_Mutlimoda_Tuning.pdf` (24 pages; the filename has typos, the real title says
"Re-Imagining"). Bib key `liu2025mrt` (in `umkc/references.bib`). Cheng Han is last and corresponding
author (UMKC); Yugyung Lee is also UMKC. Liu and Liang are equal-contribution first authors. Code:
github.com/comeandcode/MRT. Builds directly on **ReFT** (Wu et al. 2024b, `papers/reft.pdf`).

- **What it does (Abstract, Sec. 3.2):** parameter-efficient fine-tuning (PEFT) of a large multimodal
  model (LLaVA stage-one: CLIP-L vision encoder, linear projector, Vicuna-7B) by editing hidden
  *representations*, not weights. The whole model is frozen; only small "editors" are trained.
- **The editor (Eq. 1):** ψ(x) = x + Uᵀ(Wx + b − Ux). U and W are d_l × d_t with d_l ≪ d_t, and U has
  orthonormal rows. Ux = coordinates of x in the subspace; Wx + b = target coordinates; the difference
  is mapped back by Uᵀ and added. Only the part of x in the row space of U changes; the orthogonal
  complement is untouched. Justified by the linear representation hypothesis (concepts are encoded
  linearly). U is orthogonally initialized (S2).
- **Where editors go (Sec. 3.2, Fig. 2):** three places. (1) Visual: one editor per CLIP-L layer,
  applied to *all* visual tokens (except the last layer, since LLaVA uses the second-to-last). (2)
  Cross-modality: one editor on the projector output. (3) Multimodal: per LLM layer, editors on only
  the first a (prefix) and last b (suffix) *text* tokens, not the image tokens.
- **Headline result (Table 1):** 0.03% tunable parameters, MME 1580.40 vs full fine-tuning 1587.26
  (99.56%) and MixLoRA 1509.61. Beats full fine-tuning on Text-VQA, CIFAR-10, MNIST. Weak on SNLI-VE
  (33.34, below LoRA's 44.56); the paper admits this and guesses logical entailment needs a task design.
  Same parameter count as ReFT (0.03%) but MME 1580 vs 1473: the gain is from editing the vision side.
- **Controllability (Sec. 3.3, 4.3, Table 2):** "Is the object a [class] in the image?" Train three
  editors (first visual layer, projector, and the single "[class]" token at LLM layer 1), with visual
  editors acting only on the object's region of interest (RoI). Result: 100% counterfactual rate on 5
  CIFAR-10 classes (make "cat" always "No", or relabel cat as another class) with 0% effect on other
  classes. Extended to Text-VQA ("Not sure" for name/color/brand) and to rephrased prompts via a T5-small
  rephraser (S6). The paper itself links this to adversarial attacks (S10, S11).
- **Diagnostic details worth knowing:**
  - Rank (Fig. 4): best is visual rank 6, multimodal rank 4. Not monotone: rank 8/8 gives 1505.
  - Editing all text tokens instead of prefix+suffix drops MME from 1580 to 1234 (Table S3).
  - Editing length 4–6 best (Fig. 6); removing the cross-modality editor hurts least (Fig. 6 left).
  - Depth (Table 3): all layers best; sparse alternate layers (1468) beat the first half (1440) or the
    latter half (1447). **Inconsistency:** the text says "every even-number layer" but Table 3 says
    "Odd Layers". Say "every other layer" if you use it.
  - Loss landscape (Fig. 5): MRT's is flatter than MixLoRA's or M²PT's (two random directions, Li et
    al. 2018 method). S11 admits there's no standard metric for this.
  - Inference cost (Table S7): +50% time over the frozen model, vs +12.5% for LoRA, +450% for M²PT.
- **Stated limitations / future work (S9, S11):** rank is a hand-searched hyperparameter (suggest a
  small network to pick ranks); controllability as an attack surface; theory of how editing changes
  attention patterns and gradient flow; "editing all visual representations ... highlights the sparsity
  of visual information and suggests that broader editing strategies should be explored in the vision
  domain."
- **Possible connections (check before using):**
  1. **Linear algebra / geometry of the editor.** Uᵀ U is an orthogonal projection onto a d_l-dim
     subspace of R^{d_t}; the edit only acts there. A math student can talk about this for 5 minutes.
     Curiosity angle: what do the learned subspaces look like across layers or between the visual and
     text editors, and do they overlap?
  2. **Flatness and topology / TDA.** Fig. 5 is a 2-D slice through a random plane, and S11 says no
     standard metric exists. Curiosity, not a claim: whether tools like persistent homology of
     sublevel sets could describe the landscape more than a 2-D slice. **Careful:** don't propose this
     as a fix; it's an open question.
  3. **Transformers background (REU) and YOLOv5 (Hunter).** Weaker; fine as context only.
  - **Avoid:** saying MRT edits weights or adds layers (it edits activations, model frozen); saying it
    edits all text tokens (prefix and suffix only); calling it the first representation tuning method
    (ReFT came first; MRT claims first *multimodal* one).
- **5-minute interview test:** (1) derive what Eq. 1 does to the parts of x inside and outside the
  subspace; (2) why LLaVA's visual tokens aren't edited inside the LLM; (3) how ReFT differs (text
  only); (4) the controllability setup and why 100% with 0% side effects is notable; (5) what a flat
  loss landscape is supposed to mean for generalization.
