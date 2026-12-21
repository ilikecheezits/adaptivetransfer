# Adaptive Transfer for Personalized Nonverbal Vocalization Recognition

**Question.** When a new minimally speaking person has only a few labeled recordings, when does knowledge from other speakers help recognize their vocalizations, when does it hurt, and can we tell in advance?

**Status (21 Dec 2026):** planning. No code or data yet.
**Target:** IEEE ASLI 2027, regular papers due 21 April 2027.

| Read this | For |
|---|---|
| [proposal/proposal_v2.pdf](proposal/proposal_v2.pdf) | Revised proposal, ready for mentor review |
| [docs/mentor_response.md](docs/mentor_response.md) | How each mentor comment was handled, and questions for the next meeting |
| [docs/research_plan.md](docs/research_plan.md) | Hypotheses, method, theory, experiments, statistics, risks |
| [docs/literature.md](docs/literature.md) | Closest prior work, reported numbers, what is still unread |
| [docs/timeline.md](docs/timeline.md) | Week-by-week plan, go/no-go points, venues |
| [docs/paper_outline.md](docs/paper_outline.md) | Paper skeleton, figures, submission checklist |

## Decisions that shape everything

1. **Test on recording days the model has never seen.** Neighboring ReCANVo clips often come from one labeled event, so random clip splits can leak.
2. **Main results use all well-populated labels, not just "help", "more" and "yes".** Each of those three exists for only one participant (24, 22 and 123 clips).
3. **The contribution is knowing when to transfer, not the highest ReCANVo score.** Large-model fine-tuning is a baseline.
4. **The theory must be positioned against Zhang et al. (July 2026),** which already derives optimal transfer weights for a closely related classifier.
