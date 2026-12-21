# Paper outline

**Working title:** When Does Cross-Speaker Transfer Help? Adaptive Subspace Regularization for Personalized Nonverbal Vocalization Recognition

**One-sentence claim (to be earned):** Whether other speakers' data helps a new minimally speaking person can be predicted from how well the shared structure aligns with that person's vocalizations, and adapting to it reduces negative transfer.

## Contributions

1. A rule for when subspace transfer helps classification, and proof that minimizing estimation error can choose wrongly.
2. An adaptive method that sets α and k from few labeled clips.
3. A day-separated, person-level evaluation of transfer on ReCANVo, with negative transfer measured explicitly.

Drop any contribution the evidence does not support.

## Sections

| Section | Content | Evidence |
|---|---|---|
| 1. Introduction | Personal vocalizations, few labels, mixed results from earlier transfer | Narain 2021 |
| 2. Related work | ReCANVo models, negative transfer, transfer LDA | Literature notes |
| 3. Method | Embeddings, shared subspace, adaptive weight | – |
| 4. Theory | The threshold and the two values of α; proofs in an appendix | E1 |
| 5. Setup | Tasks, day splits, baselines, statistics | Data audit, E2, E3 |
| 6. Results | Shared structure, when it helps, adaptive control, LoRA | E4–E9 |
| 7. Limits and ethics | 8 people, family labels, risk of misuse | – |
| 8. Conclusion | A practical rule for when to transfer | – |

## Figures and tables

| | Shows | From |
|---|---|---|
| Fig. 1 | Method overview | – |
| Fig. 2 | Predicted and simulated help/hurt regions | E1 |
| Fig. 3 | Gain against number of clips, one line per person | E5 |
| Fig. 4 | Predicted against actual gain, one point per task | E5, E6 |
| Table 1 | All methods at 5, 10 and 20 clips, with worst cases | E6, E8 |
| Table 2 | Clip-level against day-level splits | E3 |

Fig. 4 is the most important: it tests the central claim directly.

## Before submitting

**Evidence**
- [ ] Every number traces to a saved result and reruns from scratch
- [ ] Results shown for all 8 people, including failures
- [ ] Primary and exploratory results labeled as registered
- [ ] No claim rests on treating clips as independent
- [ ] Every citation read, and literature search repeated

**Rules**
- [ ] Page limit, template and anonymity confirmed
- [ ] If review is anonymous: no names, family details or identifying links, including in the introduction
- [ ] AI-use disclosure follows the venue's policy
- [ ] Dataset cited and its license followed
- [ ] Ethics statement included
- [ ] All authors approve the final version

**Release**
- [ ] Code and exact splits public, without redistributing audio unless the license allows it
- [ ] Preprint timing agreed with mentor and allowed by the venue
