# Response to mentor comments

| Comment | What changed | Where |
|---|---|---|
| Move the method into a pretrained embedding space | Whisper, HuBERT, WavLM and Wav2Vec2 features are now the main representation. Pitch, duration and loudness features stay as a comparison. | Plan §3 |
| Make α and k learnable or selected | Three selectors are compared: a closed-form estimate, a rule learned from the other speakers, and validation on the new speaker's own clips. | Plan §3 |
| Quantify negative transfer | Defined as the change in AUROC against the same classifier trained only on that person. We report the average, how often it is negative, and how bad the worst cases are. | Plan §5 |
| Study sample size, noise and alignment | Each has a controlled simulation and a matching ReCANVo experiment. | Plan §4–5 |
| Position against 2025–2026 work | Found five ReCANVo papers from 2025–2026 (three checked in full text so far) and two closely related theory papers. LoRA is a baseline. | Literature |

## Things found along the way

1. **A July 2026 preprint overlaps with the proposed theory.** Zhang et al. (arXiv 2607.06936) model each group's class difference as a shared part plus a group-specific part, and derive the best transfer weights. Our remaining novelty is the shared *subspace*, transfer to labels no other speaker has, and the gap between the best α for estimation and the best α for classification.
2. **The original target words are too rare to carry the paper.** "Help" exists only for P05 (24 clips), "more" only for P08 (22) and "yes" only for P06 (123).
3. **Published ReCANVo scores may be optimistic.** At least two recent papers split by clip, not by day or event.
4. **There is an early theory result.** Under simplified assumptions, transfer helps classification only when the shared subspace holds more signal per dimension than the rest of the space. Minimizing estimation error always recommends some transfer, even when it hurts. A quick simulation agreed with the formulas in all 8 settings tried. It still needs a proper proof and a novelty check.

## Questions for the next meeting

1. Is ASLI 2027 (21 April) the right target, or do you prefer a journal with no deadline?
2. Is the difference from Zhang et al. enough to keep theory as a main contribution?
3. What computing is available? Frozen features need little; the LoRA baseline needs a GPU.
4. Does your institution need an ethics determination for reusing this public, de-identified dataset?
5. You mentioned recent *ensemble* work on ReCANVo. I found fusion and LoRA papers but no ensemble paper on this dataset. Which one did you have in mind?
6. Who will be an author, and in what order?
