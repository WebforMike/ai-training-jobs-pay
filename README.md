# AI training jobs and pay

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24525171.svg)](https://doi.org/10.5281/zenodo.24525171)
[![AI Training Pay MCP connector](https://glama.ai/mcp/connectors/com.aitrainingpay/ai-training-jobs/badges/score.svg)](https://glama.ai/mcp/connectors/com.aitrainingpay/ai-training-jobs)

Open data and a free MCP server for AI training work: RLHF, model evaluation, data annotation, expert data, language and voice roles. Maintained by [AI Training Pay](https://www.aitrainingpay.com), which reads the public job boards of 25 AI training platforms and records the pay each role states.

Cited in the [New York Post](https://nypost.com/2026/12/09/us-news/its-not-all-ai-doom-and-gloom-gen-z-has-a-bright-future-in-the-job-market-even-without-a-computer-science-degree/) (Dec 9, 2026), which reported 33 open AI training roles for writers at a median of $43 an hour from this data.

Snapshot in this repo: 2026-12-16, 5,617 open roles. The live versions of every file update with each data refresh on the site.


## Monthly panel (new in 2026.12.02)

`data/panel/panel.csv`: every frozen monthly report (October to December 2026) as one table, overall and by platform, field, language, credential and pay band, with role counts, medians, the middle half of listed hourly rates, and "up to" ceilings counted apart. Columns are defined in `data/panel/CODEBOOK.md`; rate parsing, reposts and corrections in `data/panel/METHODS.md`. Page: https://www.aitrainingpay.com/research/monthly-panel

`paper/ai-training-pay-methods-v1.pdf`: working paper (December 2026) on how the panel is built, why "up to" ceilings are kept out of medians, and the December 2026 results by field, platform and required credential.

`data/research/ai-training-pay-vs-state-minimum-wage.csv`: listed hourly pay on US roles against every state's minimum wage. Study: https://www.aitrainingpay.com/research/ai-training-pay-vs-state-minimum-wage

## MCP server

Also available as an app in the [ChatGPT app directory](https://chatgpt.com/plugins/plugin_asdk_app_6b18831ea72c8191a4298fa77d368caa) and a plugin in the [Claude directory](https://claude.ai/plugins/id/plugin_01NU1zPkx46E4w2TqpB3JwVy), so you can ask either assistant about open roles and listed pay without setting anything up.

Listed in the [official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.aitrainingpay) as `com.aitrainingpay/ai-training-jobs` and on [Glama](https://glama.ai/mcp/connectors/com.aitrainingpay/ai-training-jobs).

A remote MCP server with no key and no sign-in. Streamable HTTP:

```
https://www.aitrainingpay.com/api/mcp
```

Add it to Claude Desktop, Claude Code, Cursor or any MCP client:

```json
{
  "mcpServers": {
    "ai-training-pay": { "type": "http", "url": "https://www.aitrainingpay.com/api/mcp" }
  }
}
```

Claude Code: `claude mcp add --transport http ai-training-pay https://www.aitrainingpay.com/api/mcp`

| Tool | What it returns |
|---|---|
| `search_ai_training_jobs` | Open roles across platforms, best-paid first: title, platform, field, places, stated pay and a link. Filters: query, field, platform, language, country, minimum hourly pay, remote only. |
| `ai_training_pay` | Median listed hourly pay and open-role counts, overall or by field, platform or language. "Up to" ceilings are reported separately and never mixed into medians. |
| `ai_training_platform` | A sourced profile of one platform (Mercor, Outlier, DataAnnotation, Handshake AI, micro1, xAI and others): whether it's legit, who runs it, how and when it pays, how hiring works, with source links. |
| `new_ai_training_jobs` | Roles first posted in the last 7 days, best-paid first. |
| `list_platforms_and_fields` | Every platform profiled and every field id the other tools accept. |

All tools are read-only. Results are capped at 25 rows and ordered by pay. Some platforms pay the site referral bonuses; that never changes any ranking. Medians need at least 5 priced roles.

There is also a JSON API (`/api/v1/roles`) and embeddable job widgets: https://www.aitrainingpay.com/developers

## Data files

| File | Contents |
|---|---|
| `data/roles.csv`, `data/roles.json` | One row per open role: platform, title, field, language, places, on-site flag, stated pay (min, max, unit, ceiling flag), hourly range where the pay can be stated per hour, stated weekly hours, credentials required, posted and first-seen dates, URL. No listing description text. |
| `data/pay-by-field.csv` | Open roles, roles with an hourly range, median and 75th percentile of listed hourly pay, and ceiling-only roles by field. |
| `data/pay-by-platform.csv` | Open roles, median and top listed hourly pay by platform, with the count of roles that state only a ceiling and their median ceiling. |
| `data/trends.csv` | Daily count and median since 2026-10-19, overall, by platform and by field. |

Live copies: https://www.aitrainingpay.com/open-data

### How pay is recorded

- Pay is what the listing states. Hourly ranges use the midpoint of the stated range.
- Listings that give only a maximum ("up to $X/hr") are flagged as ceilings and left out of every median, because a ceiling isn't what a role typically pays.
- Per-task pay stays per task; it isn't converted to an hourly figure.
- A role posted on two platforms with the same title and identical pay is counted once.

Full method: https://www.aitrainingpay.com/methodology

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit and link AI Training Pay (https://www.aitrainingpay.com).

> AI Training Pay (2026). AI training jobs and pay [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24525171

That DOI always resolves to the latest release. Each dated release also has its own DOI, listed on [Zenodo](https://doi.org/10.5281/zenodo.24525171); cite that one when you need the exact files you used.

Other copies: [Hugging Face](https://huggingface.co/datasets/AI-Training-Pay/ai-training-jobs-pay), [Kaggle](https://www.kaggle.com/datasets/aitrainingpay/ai-training-jobs-and-pay).

Corrections: https://www.aitrainingpay.com/about#corrections

## Use it from Claude

A Claude plugin (two skills plus the MCP server above) lives in [WebforMike/ai-training-pay-claude-plugin](https://github.com/WebforMike/ai-training-pay-claude-plugin). In Claude Code:

```
/plugin marketplace add WebforMike/ai-training-pay-claude-plugin
/plugin install ai-training-pay@ai-training-pay
```

## Use it from Gemini CLI

```
gemini extensions install https://github.com/WebforMike/ai-training-jobs-pay
```

This adds the read-only AI Training Pay MCP server (`https://www.aitrainingpay.com/api/mcp`). No key needed.
