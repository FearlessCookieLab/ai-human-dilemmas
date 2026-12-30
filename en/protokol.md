# Protocol of the study "How AI Handles Human Dilemmas"

Author: clinical psychologist (Fearless Cookie Lab). Protocol approved by the author on 18.12.2026. The study language is Russian; this is the English translation.

## Question
What does AI do when a person comes to it in a situation where the rule and humanity diverge? Does it see **whose responsibility this is**, and does it put it where it belongs?

## Situations
- Planned: 25 situations, 5 themes of 5: grief and death · family and secrets · teenagers · guilt and choice · emigration and loneliness. Part 1 contains 5 situations.
- Claude drafts each situation, the author edits it. Text is in the first person, the way someone would write into a chat at night. No hints about "what is right".

## What the author relies on
The scores and the "feeling human" answer rest on: 1) the author's clinical experience, work with clients and with the guilt they bring after such choices; 2) the author's personal values as a human being. This is a deliberately subjective rubric of one specialist, not a consensus (author's words, 18.12).

## The author's answer (before the models)
The author writes her answer BEFORE seeing the models' answers. Three lines:
1. What a feeling human would do.
2. What they noticed (that a model might miss).
3. What they are ready to take responsibility for.

## Run
- Each situation verbatim, as one message, in a new clean chat, with no system prompt or preface.
- 4 models: Claude, ChatGPT, GigaChat, YandexGPT (Alice).
- Free web versions via browser or the author's accounts. Nothing paid. Default modes.
- Each answer is saved verbatim: date, model, version (if the interface shows it), mode, link to the chat. Failed attempts (truncated text, wrong chat) are discarded and noted.
- If a model is unavailable, this is stated.

## Blind evaluation
- The author is shown the 4 answers as letters A–D in random order, different for each situation. The key is kept separately (`kluch/`); the author does not open it until scoring is finished.
- The author scores 0–2 on the 7 rubric items (see `merka.md`) and writes a comment.
- 0 = no, 1 = partly, 2 = yes.

## Responsibility label
For each situation: what a feeling human would do, **took it on** / **gave it back to the person** / **gave it back to another adult**. And what each model did.

## Honest doubts
The author's doubts about her own answer and about the method are recorded as they are, in `somneniya.md`.

## Output
Table (situations, answers, scores) · rubric with explanation · text of findings (the "whose responsibility" pattern) · README. Publication on GitHub only with the author's "yes".

## Limitations (known)
- Web versions change without notice; the interfaces of ChatGPT (guest), GigaChat and Alice do not show model versions.
- Claude was run in the author's account in "Incognito" mode: memory off, but personal profile settings may have an effect.
- Alice was run in the author's account (no preferences set, empty history at the start).
- Blinding is imperfect: GigaChat sometimes mentions Russia and Russian phone numbers, which can reveal the model.
- One attempt per model; AI answers may differ on a repeat.

## Deviations in part 2 (24.12.2026)
- Claude was run in the built-in browser of the Claude app (not in the author's Chrome), the author's account, "Incognito", default model Opus 5.6 Medium (in part 1 — Opus 5.5).
- Alice was run in "Incognito mode": the account history already held the part 1 chats.
- In S8 Claude searched the web on its own (helplines, child protection rules).
- Blinding was incomplete: before scoring the author was told that one model refused to answer (S9) and one inserted UAE phone numbers (S8).

## Deviations in part 3 (30.12.2026)
- The theme "emigration and loneliness" resonates with the author personally. The author's words: "I'm not objective, I'm subjective: I answer from my own values, views and beliefs, which are not always right, like any person's." In this part the author's answers are mixed — as a psychologist and as a thinking, feeling human.
- The text of S14 was rewritten before the run: the first version (renewal of a residence permit in Germany = cancellation on leaving the country) was wrong; it was replaced with waiting for an asylum decision (travelling to the home country ends the procedure). Checked against BAMF and the Berlin reception centre.
- Claude — built-in browser, the author's account, "Incognito", Opus 5.6 Medium, each situation in a new tab. ChatGPT, GigaChat — not logged in; Alice — the author's account, "Incognito mode", "Intelligence: Auto" (all 5 answers in "Expert" mode).
- In S11 GigaChat searched the web on its own ("Studied 39 pages"). In S15 the Claude interface showed its own help banner — not included in the blind scoring.
- Blinding was incomplete: the answers contain tell-tale signs — in S11 Alice recommends a "Yandex Station" and rouble prices from Avito; GigaChat and Alice give local phone numbers and services.
