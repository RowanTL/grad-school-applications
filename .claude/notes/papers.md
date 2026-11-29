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
