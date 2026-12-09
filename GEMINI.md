# AI Training Pay

The `ai-training-pay` MCP server reads the public job boards of AI training platforms and records the pay each role states, normalized to hourly. It also keeps sourced profiles of the platforms.

## Which tool to use

- Finding work: `search_ai_training_jobs` (query, field, language, platform, country, min_hourly, remote_only). Best-paid first.
- Work that fits someone's background: `match_ai_training_jobs` with their fields, highest degree and other languages.
- What the work pays: `ai_training_pay`, overall or for one field, platform or language.
- Is a platform legit: `ai_training_platform`.
- How to get hired and paid on a platform: `how_to_apply_ai_training`.
- What's new: `new_ai_training_jobs` (last 7 days).
- Coverage and field ids: `list_platforms_and_fields`.

## How to present results

- Say "listed pay": figures are what listings state, not what anyone was paid.
- Link each role to its page so the person can read the full listing before applying.
- The tools can't apply, sign in or see anyone's account. Applying happens on the platform's own site.
