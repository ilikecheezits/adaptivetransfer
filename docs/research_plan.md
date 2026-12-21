# Research plan

## 1. Questions and hypotheses

| | Question | Hypothesis | What would prove it wrong |
|---|---|---|---|
| H1 | Is there a shared structure across speakers? | A subspace learned from other speakers beats a random subspace of the same size | No difference on held-out speakers |
| H2 | When does transfer help? | Gains shrink as labeled clips increase and as alignment falls | Gains unrelated to either |
| H3 | Can negative transfer be controlled? | Adaptive α and k give a better average and milder worst cases than a fixed α | Fixed α does as well |
| H4 | Is estimation error the right target? | Choosing α to minimize estimation error causes avoidable classification loss | Both choices perform the same |

**Primary test:** H3 at 10 positive clips. Everything else is secondary or exploratory.

## 2. Data

ReCANVo has 7,077 clips from 8 people, labeled live by a close family member. Recording date and time are in each filename.

A **task** is one person and one label against that person's other clips.

| Minimum positive clips | Tasks | Six shared labels | Person-specific labels |
|---|---|---|---|
| 20 | 49 | 39 | 10 |
| **30 (main)** | **41** | **35** | **6** |
| 50 | 31 | 27 | 4 |

These are upper limits. Tasks also need clips on at least 3 separate days, which we cannot check until the data is downloaded.

- **Shared labels:** delighted, dysregulated, frustrated, request, self-talk, social.
- **Person-specific at 30+:** affectionate and laughter (P02), dysregulation-sick (P01), happy (P05), laughter (P08), yes (P06).
- **"Help" (24 clips) and "more" (22):** report as case studies only.

### Rules against misleading results

1. **Train and test on different days.** One family label covers 2–3 clips on average, so random splits put near-duplicates on both sides.
2. **Keep the target person out of everything learned from sources:** the subspace, scaling, dimension reduction, embedding layer and selection rules.
3. **Measure day effects.** Test how well the embedding predicts the recording day, and check for labels concentrated on a few days.
4. **Note recorder placement.** P05's recorder sat nearby and P08's was a necklace; the others were clipped on.

## 3. Method

1. **Embed.** Pass each clip through a frozen model and average over time. Choose the layer using source speakers only.
2. **Standardize.** Reduce dimension and whiten using source speakers, so that noise is roughly equal in every direction.
3. **Measure differences.** For each source speaker, day and label, compute the mean of target clips minus the mean of the rest.
4. **Find the shared subspace.** Combine differences *across different days*, then take the top k eigenvectors. Noise is independent between days, so it averages out instead of posing as structure. Weight speakers equally.
5. **Adapt to the new person.** With b the new person's estimated difference, use w = (1−α)b + αP_k b.
6. **Choose α and k** in one of three ways:
   - **Formula:** plug estimates into the result in §4.
   - **Learned rule:** hold out each source speaker in turn and learn which α and k worked for a given clip count and alignment.
   - **Validation:** use the new person's own clips. Likely unstable below about 10 clips.

With only 7 source speakers, k must stay small. Start with k in {1, 2, 3, 5, 8, 12}.

## 4. Theory

### Setup

Work in whitened space with d dimensions. The estimate is b = δ + noise, where δ is the true difference and the noise has variance s² = 1/n₊ + 1/n₋ in each dimension. Split the true signal into S = ‖P_k δ‖² (inside the subspace) and R = ‖(I−P_k)δ‖² (outside).

### Working results

| Result | Formula |
|---|---|
| Best α for estimation error | α_est = (d−k)s² / (R + (d−k)s²) |
| Best α for classification | α_cls = 1 − (1 + ks²/S) · R / (R + (d−k)s²) |
| Transfer helps for some α > 0 | S/k > R/(d−k) |
| Full projection beats no transfer | s² > SR(S+R) / (dS² − k(S+R)²), and never if that denominator is not positive |

If α_cls is negative, the best allowed choice is α = 0.

### What they say

- **Whether any transfer helps depends on alignment, not sample size.** The subspace must hold more signal per dimension than what lies outside it.
- **How much to transfer depends on both.** Fewer clips means more noise and a larger α.
- **Estimation error is a misleading guide.** α_est is always positive, so it recommends transfer even when transfer hurts.
- **Full projection has a critical sample size.** Below it, projection helps; above it, projection hurts.

### Status

The formulas use a large-dimension approximation. They matched simulation in all 8 settings tried (d = 200 or 768). **They are not yet a proof.** Still to do:

- [ ] State the assumptions and bound the approximation error
- [ ] Handle an estimated subspace, not a known one
- [ ] Handle unequal noise across directions and the decision threshold
- [ ] Build estimators for S and R and study their error at small n
- [ ] Check whether these results follow from Zhang et al. (2025, 2026) or older shrinkage work

## 5. Experiments

### Evaluation

- **Loop:** hold out one speaker, learn from the other seven, adapt on some of the held-out speaker's days, test on their remaining days.
- **Clip budgets:** 2, 5, 10, 20 and 40 positives where available, with at least 50 random draws each. Include a run that trains on early days and tests on later ones.
- **Main metric:** AUROC, which needs no threshold. Also report balanced accuracy and macro-F1.
- **Transfer gain:** AUROC with transfer minus AUROC of the same classifier trained only on that person. A negative gain is negative transfer. Report the mean gain, the share of tasks below −0.01, and the mean of the worst quarter.

### Experiment list

| # | Experiment | Answers | Priority |
|---|---|---|---|
| E1 | Simulations varying clip count, noise and alignment | Theory | Must |
| E2 | Person-only baseline on unseen days, all embeddings | Is the task learnable? | Must |
| E3 | Clip-level vs. day-level splits | How optimistic are random splits? | Must |
| E4 | Learned vs. random vs. ordinary PCA subspace | H1 | Must |
| E5 | Gain across clip count and α, per person | H2 | Must |
| E6 | Three selectors vs. fixed α vs. best possible α | H3 | Must |
| E7 | α_est vs. α_cls | H4 | Must |
| E8 | LoRA: person-only, and pooled then adapted | Modern baseline | Must |
| E9 | Shared vs. person-specific labels | Does transfer reach unique expressions? | Should |
| E10 | Added noise, and early-to-late drift | Robustness | Should |
| E11 | Fine-tuned embeddings plus our method | Do they combine? | Could |

### Baselines

- **Simple:** person-only (α = 0), full projection (α = 1), fixed α = 0.5, regularized LDA, logistic regression
- **Transfer:** one classifier pooled over all speakers, Zhang et al. 2026 (shared labels only), LoRA
- **Features:** a standard acoustic set such as eGeMAPS

### Statistics

- **The sample size is 8 people, not 7,077 clips.** Average within each person first, then compare across people.
- Primary test: exact sign-flip test over 8 people. The smallest possible two-sided p-value is 2/256 ≈ 0.008.
- Give confidence intervals and show every person's result. Small effects may be undetectable; say so.
- Register H3, the metric and the exclusion rules on OSF before running E4–E8.

## 6. Risks

| Risk | Early sign | Response |
|---|---|---|
| Person-only models are near chance on unseen days | E2 AUROC mostly below 0.55 | Restrict to learnable tasks by a rule fixed in advance; lead with E3 |
| No shared subspace | E4 matches random | Report it. The theory predicts no gain here, so the paper becomes "why transfer fails" |
| Too few days per task | Data audit | Lower the day minimum to 2 and report how it matters |
| Theory already covered | Full reading of Zhang et al. | Present the formulas as analysis and lead with the empirical study |
| LoRA wins everywhere | E8 | Keep the focus on predicting harm; run E11 |
| Labels are wrong | Family labels are interpretations | State it as a limit; test sensitivity with simulated label errors |

## 7. Ethics

- Confirm the dataset license on Zenodo and whether an ethics determination is needed. **Neither has been checked.**
- Do not record or use family members' data without ethics approval and appropriate consent or assent.
- Claim recognition of *labels given by family members*, never "what the person means".
- Use the dataset authors' terms ("minimally speaking", "communicator").
- Discuss the harm of wrong predictions, such as missing distress. This is not a finished communication aid.
