# Timeline

Assumes about 8–10 hours a week. **Adjust this first if it is wrong.**

## Venue

| Venue | Deadline | Verdict |
|---|---|---|
| **IEEE ASLI 2027**, Singapore | 21 Apr 2027 (revisions 28 Apr) | **Target.** Speech audience, realistic date |
| WASPAA 2027, Finland | Abstract 14 Apr, paper 21 Apr 2027 | Alternative, same week |
| Interspeech 2027, São Paulo | 9 Feb 2027 (update 16 Feb) | Strong thematic fit ("Speech, Society, and Minorities"), but only 7 weeks away. Not recommended |
| CHIL 2027, Chicago | 3 Feb 2027 | Too soon |
| Journal, such as IEEE TASLP | None | Fallback, or an extended version with full theory |

Interspeech and CHIL dates come from their official sites. **ASLI and WASPAA dates come from search results; confirm them on the official pages this week.**

## Schedule

| Weeks | Dates | Work | Done when |
|---|---|---|---|
| 1–2 | 21 Dec – 3 Jan | Read both Zhang papers. Mentor review of proposal. Confirm venue, license, ethics | Proposal approved |
| 3 | 4 – 10 Jan | Download and audit data: clips and days per task | Final task list |
| 4–5 | 11 – 24 Jan | Embeddings, person-only baseline, split comparison (E2, E3) | **Gate 1** |
| 6 | 25 – 31 Jan | Simulations (E1). Tidy the theory. Register the plan on OSF | Registration posted |
| 7–8 | 1 – 14 Feb | Shared subspace, gain maps (E4, E5) | **Gate 2** |
| 9–10 | 15 – 28 Feb | Selectors, α comparison (E6, E7) | Main result known |
| 11–12 | 1 – 14 Mar | LoRA baseline (E8), person-specific labels (E9) | Results table full |
| 13 | 15 – 21 Mar | Robustness (E10). Freeze experiments | **Gate 3** |
| 14–15 | 22 Mar – 4 Apr | Full draft | Draft to mentor |
| 16–17 | 5 – 18 Apr | Revise. Repeat literature search. Reproduce all numbers from scratch | Final PDF |
| 18 | 19 – 21 Apr | Submit | Submitted by 20 Apr |

Write methods and related work as you go. Do not leave all writing to week 14.

## Gates

**Gate 1, 24 Jan: is the task learnable?**
Go if at least half the tasks reach AUROC 0.60 on unseen days with 20 positives. Otherwise use the first response in the risk table.

**Gate 2, 14 Feb: is there shared structure?**
Go if the learned subspace beats the random one for at least 6 of 8 people. Otherwise switch to the "why transfer fails" paper. Same experiments, different story.

**Gate 3, 21 Mar: is it ready to write?**
Go if E1–E8 are complete and rerun cleanly. Otherwise move to a journal and drop the April deadline.

The gate numbers are judgment calls. Agree on them with your mentor before seeing results.

## If time runs short

Cut in this order: E11, E10, extra embedding models beyond two, E9. Never cut E3, E4 or the LoRA baseline.

## This week

- [ ] Send the proposal PDF and mentor response to your mentor
- [ ] Read Zhang et al. 2026 in full
- [ ] Confirm ASLI dates, page limit, anonymity and AI-use rules
- [ ] Check the ReCANVo license on Zenodo
