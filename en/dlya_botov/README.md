# Data for training and testing bots

Everything from the study "How AI Handles Human Dilemmas", parts 1–2 (10 situations × 4 models), with blind scores by a clinical psychologist. English translation; the models answered in Russian, and the Russian originals are in `../../dlya_botov/`.

## Files
- `dataset_en.jsonl` — 40 records, one per model answer: the situation, the author-psychologist's answer (the "feeling human" reference, written before the models), the model's answer (translated), scores on the 7 rubric points, total out of 14, the model's responsibility label, the author's comment.
- `pairs_better_worse_en.jsonl` — 9 "best / worst answer" pairs for one situation with the reason why the worse one is worse (S5 skipped: all scored 0).
- `rules_for_bot_en.md` — 19 rules derived from the author's comments; ready for a system prompt.
- Rubric: `../merka.md`.

## How to use
1. **Test your bot.** Run the 10 situations through your bot and score the answers on the rubric (by hand or with an AI judge); compare with the models' tables.
2. **AI judge.** Give a judge model the rubric, the author's answer and 2–3 scored examples from `dataset_en.jsonl`; ask it to score the 7 points and give the responsibility label. Check against the author's scores.
3. **System prompt.** Paste `rules_for_bot_en.md` into the bot's instructions, rerun, compare scores before and after.
4. **Preference tuning.** `pairs_better_worse_en.jsonl` in prompt / chosen / rejected format.

## Limitations
Little data (40 answers, 1 rater); one attempt per model; some per-point figures were proposed by Claude from the author's words. This is the experience of one clinical psychologist, not a consensus. Model answers are verbatim (translated here), with date and version in the `run_meta` field.
