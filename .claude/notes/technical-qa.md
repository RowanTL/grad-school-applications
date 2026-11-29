# Technical Q&A From the Session

These are for your own understanding. Most of this is **not** meant for the statement.
You decided (correctly) not to propose solutions you can't defend.

---

## Q1. Manifold Mixup Thm 1: how do you add AᵀH to "the vector" b1_dᵀ?

You don't. **b1_dᵀ is a d×d matrix**, so it's ordinary matrix addition.

- b ∈ ℝᵈ is a **column vector** (d×1). The theorem says "b ∈ ℝᵈ"; it's *not* a scalar.
- 1_dᵀ is a row of ones (1×d).
- b1_dᵀ is their outer product, (d×1)(1×d) = d×d. Every column of it is b:

```
b 1_dᵀ = [ b  b  …  b ]   (d copies of b as columns)
```

- A ∈ ℝ^{dim(H)×d}, so Aᵀ is d×dim(H). H is dim(H)×d, so AᵀH is d×d. The shapes match.

**Meaning:** adding b1_dᵀ adds the bias b to *every column* of AᵀH, like broadcasting
`A.T @ H + b[:, None]` in NumPy. Column k reads Aᵀ H_{:,k} + b = e_k: the linear
classifier f\*(h) = Aᵀh + b sends class k's representation to its one-hot label. So
AᵀH + b1_dᵀ = I packs "f\* classifies every class correctly" into one equation.

**Why b must be a vector:** (1) if b were a scalar, b1_dᵀ would be 1×d and couldn't be
added to a d×d matrix; (2) f\*(h) = Aᵀh + b has to output a vector in ℝᵈ. A scalar
version would need b·1_d1_dᵀ, which is the special case b = β1_d.

**Why AᵀH only needs rank d − 1:** rank(sum) ≤ sum of ranks, and b1_dᵀ has rank 1, so
AᵀH needs rank ≥ d − 1. For example, b = (1/d)·1_d gives AᵀH = I − (1/d)11ᵀ (the centering
matrix), whose rank is exactly d − 1. That's where dim(H) ≥ d − 1 comes from.
Corollary 1 then follows: A has a null space of dimension dim(H) − d + 1, and each class
can move freely within it. That's the "flattening".

## Q2. Did SimLBR have problems with the manifold not being good?

Yes: DINOv2. See the SimLBR section in `papers.md`. Short version: LBR helped a lot in
DINOv3 and did nothing, or slightly hurt, in DINOv2 (Table 5). The authors blame the
manifold structure of weaker embeddings but **don't test it**. Confounds: the backbones
differ in many ways, and DINOv3 is ahead even without LBR.

Possible ways to test it (for interest, not the SoP): check whether blended latents stay
near the real-embedding manifold (e.g. kNN distance to real embeddings, or local
linearity), or fine-tune the backbone or a projection head with LBR and see whether
DINOv2 recovers.

## Q3. Is SimLBR saying it differs from Manifold Mixup?

Yes. Your reading was right: Sec. 4.1 cites [36, 46] (Self-Blended Images and Manifold
Mixup) as the prior blending work SimLBR is "fundamentally different" from. But the one
difference they spell out, *latent vs pixel* blending, doesn't separate them from Manifold
Mixup, which is already latent. The real differences are hard vs soft labels, real×fake
pairs only, an asymmetric α, a frozen backbone, and the goal. See the table in `papers.md`.

## Q4. Rong & Ju: can clamping the time function f remove p-pairs outside the envelope?

**No.**

- **p-pairs come from the filter π (cell order), not from f.** f only puts times on the
  pairs, and persistence = f(d) − f(b). Replace f by g∘f, keep the same tie-breaking order,
  and you get **the same pairs, the same boundary matrix and the same PHAT cost.** PHAT is
  the bottleneck (Root: 1448 of 1600 s).
- **Pairs with both cells clamped to the same constant** (both inside the core, or both
  outside N) get persistence 0. But they were already **inactive** (an active pair needs
  f(b) < 0 < f(d)), so the method ignored them anyway. Nothing gained.
- **Pairs with birth clamped low and death clamped high** stay active, but their
  persistence gets squeezed. Example: persistence 9 (from −8 to 1) and 5 (from −4 to 1),
  with the core clamped to −2, both become 3. Since "major" means top-b_k persistence,
  **the ranking ties and the wrong feature can be kept.** Clamping actively damages selection.
- If you rebuild π from g∘f with different tie-breaking, the specific birth and death
  cells can change, and the cuts and fills are grown from those cells (Sec. 5.3). If you
  clamp at all, keep the original order as the tie-breaker.

**What would actually help is shrinking X itself**: restrict it to the envelope N and
shrink C. That runs into two assumptions:
1. X must have **trivial topology** (Sec. 5.1), and N generally doesn't.
2. The **shape/background duality** (Sec. 3.3) is stated for the whole complex.

Directions (unverified): homotopy-preserving simple collapses inside C and outside N (the
paper already uses simple collapses for generating sets); or VHS's C → S → N approach,
looking only at classes that die on entering N.

**Outcome:** you decided this was beyond what you can defend right now and dropped it
from the SoP. That was the right call.

## Q5. How do you show interest without proposing a solution?

See the README ("The guiding principle"). Pointing at a gap the authors themselves name,
like VHS's two-parameter persistence remark, TTE's time direction or SimLBR's DINOv2
result, and saying "I want to understand this" is a perfectly good research interest.

## Q6. Is TTE's summed loss like lexicase selection?

**No, it's the opposite, and that contrast is the connection.**

- **TTE** collapses three objectives into one scalar with fixed, hand-chosen weights
  (L_con + 100·L_recon + 0.1·L_align, Eq. 8).
- **Lexicase selection** (from Spector's group, the PushGP lineage) never aggregates. Each
  selection event shuffles the test cases and filters the population case by case, keeping
  only the best on each in turn. The point is that a specialist that solves a hard case
  isn't averaged away by an overall fitness score.

What makes the contrast defensible, from the paper:
- The weights are never swept (only whole losses are removed), so how sensitive TTE is to
  the balance is an untested question.
- Each loss helps different tasks (Sec. 4.2).
- In appendix Table 1, coordinate conditioning is better on EcoRegion and Housing but worse
  on average: exactly the kind of trade-off an aggregate score hides.

Your background for it: an evolutionary computation course, and a rewrite of PushGP in Rust
(on your GitHub). If Jacobs asks how lexicase could apply to gradient training, look up
gradient lexicase selection (Ding & Spector, ICLR 2022). **Unverified; check it before
citing or discussing.**

**Outcome:** the statement ends the TTE part with "I would like to learn how representation
learning balances competing objectives, and whether ideas from evolutionary computing
could be transferred." That's curiosity, not a proposal, which fits the guiding principle.
