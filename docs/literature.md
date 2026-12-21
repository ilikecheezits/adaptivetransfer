# Literature and positioning

"Read" means the relevant sections were checked in the paper itself. Anything else must be read before it is cited.

## Work on ReCANVo

| Paper | What it does | Reported result | How it split the data | Checked |
|---|---|---|---|---|
| Johnson et al. 2023, *Scientific Data* | The dataset: 7,077 clips, 8 people | None | n/a | Read |
| Narain et al. 2021, ICML workshop | Fine-tunes small networks per person | Clear gains for P03 and P11 only | 5-fold, with a cap on clips per session | Read |
| Shah & Johnson 2025, ICASSP | Fuses Wav2Vec2, spectrogram and acoustic features | Not checked | Not checked | Search summary only |
| Márquez Villacís et al. 2025, CLiC-it | Whisper, HuBERT, WavLM, Wav2Vec2; frozen vs. LoRA and others | Macro-F1: Whisper Base 37.3 frozen, 53.3 with LoRA | 80/10/10 of clips | Read |
| Shah & Johnson 2025, EMNLP (N-CORE) | Separates speaker from emotion information | Macro-F1: HuBERT 55.9, N-CORE (HuBERT) 54.0 | 80/20; grouping not stated | Read |
| Feng et al. 2026, EMNLP (ChildVox) | Benchmark of audio models on child sounds | Macro-F1: BabyHuBERT 0.446, SSAST 0.444, Whisper-Large 0.359 | 5-fold by clip | Read |
| Timucin 2026, *Multimedia Tools and Applications* | Identifies the speaker | Not checked | Not checked | Search summary only |

**Do not rank these scores against each other.** Label sets and splits differ.

### What this means for us

- **Speaker identity is easy to detect.** N-CORE reports about 95% accuracy at naming the speaker. Its authors warn that models may use the speaker to guess the emotion, because labels are unevenly spread across people. We avoid this by always classifying within one person.
- **voc2vec needs care.** The N-CORE paper says ReCANVo was in its pre-training data. If used, flag it and keep it out of the main result.
- **The abstract of Narain et al. says two of eight improved.** The text also reports small gains for P01, P02, P06 and P08 with some source datasets. Say "clear improvement for two of eight".

## Theory

| Paper | Relevance | Checked |
|---|---|---|
| Zhang, Fan, Luo & Hu 2026, arXiv 2607.06936 | **Closest work.** Shared signal plus domain-specific deviation; optimal weights for combining domains in linear discriminant analysis (LDA) | Introduction, model, first theorems, conclusion |
| Zhang et al. 2025, arXiv 2501.02411 | Transfer for regularized LDA with random class differences | Search summary only |
| Dhifallah & Lu 2021, *Entropy* | Sharp switch between negative and positive transfer as task similarity changes | Search summary only |
| Zhang et al. 2020, arXiv 2009.00909 | Survey of negative transfer | Search summary only |

### How we differ from Zhang et al. 2026

| | Zhang et al. | This project |
|---|---|---|
| What is shared | One signal direction | A subspace of several directions |
| Source and target task | Same classification task everywhere | The target label may be unique to that person |
| Transfer control | One weight per source domain | α and k on the person's own estimate |
| Focus | Optimal weights | When transfer helps or hurts, and where estimation error misleads |
| Data | Multi-site biomedical data | Few-shot vocalizations, unseen days |

Their classifier should also be a baseline on the six shared labels, where its assumptions make sense.

## The gap we claim

> We found no work that predicts, for a new minimally speaking person with few labeled clips, whether cross-speaker transfer will help or hurt, and tests that prediction on unseen recording days.

This rests on a limited search. Repeat it in January and again before submission.

## Reading order

1. Zhang et al. 2026, in full, including proofs
2. Zhang et al. 2025
3. Shah & Johnson 2025 (ICASSP)
4. J. Narain's 2021 MIT PhD thesis, for session and segmentation details
5. Dhifallah & Lu 2021
6. Original papers for Whisper, HuBERT, WavLM, Wav2Vec2 and LoRA

## Links

- Johnson 2023: https://doi.org/10.1038/s41597-023-02405-7 (data: https://doi.org/10.5281/zenodo.5786859)
- Narain 2021: https://www.media.mit.edu/publications/transfer-learning-with-real-world-nonverbal-vocalizations-from-minimally-speaking-individuals
- Narain thesis: https://dspace.mit.edu/handle/1721.1/140101
- Shah & Johnson ICASSP 2025: https://doi.org/10.1109/ICASSP49660.2025.10889317
- Márquez Villacís 2025: https://aclanthology.org/2025.clicit-1.65.pdf
- N-CORE 2025: https://aclanthology.org/2025.emnlp-main.1693.pdf
- ChildVox 2026: https://aclanthology.org/2026.emnlp-main.1756.pdf
- Timucin 2026: https://doi.org/10.1007/s11042-026-21832-3
- Zhang 2026: https://arxiv.org/abs/2607.06936
- Zhang 2025: https://arxiv.org/abs/2501.02411
- Dhifallah & Lu 2021: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8066313/
- Negative transfer survey: https://arxiv.org/abs/2009.00909
