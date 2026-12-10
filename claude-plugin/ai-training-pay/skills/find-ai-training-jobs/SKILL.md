---
name: find-ai-training-jobs
description: Find open AI training jobs (RLHF, model evaluation, annotation, expert data work) that fit a person's field, languages, degree, country or pay floor, and answer what this work pays, using the AI Training Pay tools. Use when someone asks about AI trainer jobs, getting paid to train AI, remote AI work for their profession, or what AI training pays.
---

# Find AI training jobs and what they pay

AI Training Pay reads the public job boards of AI training platforms (Mercor, micro1, Handshake AI, Turing, DataAnnotation, OpenTrain AI and others) every one to two days and records the pay each role states, normalized to hourly.

## Pick the tool

- **A person describes their background** (profession, degree, languages): call `match_ai_training_jobs` with their `fields`, highest `degree` and other `languages`. It returns roles whose required credentials they already hold, best-paid first, and counts roles that ask for one more degree.
- **A search by words** (a profession, skill, language or platform): call `search_ai_training_jobs`. Use `query` for title words, `field` for a field id, `min_hourly` for a pay floor in USD, `remote_only` for remote roles and `country` for where the person lives.
- **What the work pays**: call `ai_training_pay`, overall or for one field, platform or language.
- **How to apply or get past the first step** on a platform: call `how_to_apply_ai_training` with the platform name. It returns the steps to a first payment, stated waits and why applications stall, from the platform's own pages.
- **What's new this week**: call `new_ai_training_jobs`.
- **Field ids or which platforms are covered**: call `list_platforms_and_fields` first.

## Present results honestly

- Say "listed pay": figures are what listings state, not what anyone was paid. Keep "up to" ceilings separate from ranges; never compare a ceiling with a range midpoint.
- Keep the order the tools return (best-paid first). Never reorder by platform or by anything else.
- Link each role to its page so the person reads the full listing before applying. Applying happens on the platform's own site; the tools can't apply, sign in or see anyone's account.
- If the person names a country, pass it: many roles are open only to certain countries.
- If no role fits, say so plainly and suggest widening the field, pay floor or country rather than padding the answer.
