# AI Training Pay plugin for Claude

Find open AI training jobs and check AI training platforms from inside Claude. AI Training Pay reads the public job boards of AI training platforms (Mercor, micro1, Handshake AI, Turing, DataAnnotation, OpenTrain AI and others) every one to two days and records the pay each role states, normalized to hourly. It also keeps sourced profiles of each platform: whether it's legit, who runs it, how and when it pays, and how hiring works.

## Install

In Claude Code:

```
/plugin marketplace add WebforMike/ai-training-jobs-pay
/plugin install ai-training-pay@ai-training-pay
```

Or add the AI Training Pay connector from the Claude directory.

## What's in the plugin

- **Skill `find-ai-training-jobs`**: matches roles to a person's field, degree, languages, country and pay floor, and answers what the work pays.
- **Skill `check-ai-training-platform`**: answers "is this platform legit?" with the verdict, payment terms and source links.
- **MCP server reference** to the AI Training Pay connector at `https://www.aitrainingpay.com/api/mcp` (remote, Streamable HTTP).

## What it sends and stores

The plugin runs no local code. When Claude uses a tool, the tool's arguments (search words, field, language, country, degree, pay floor or platform name) are sent to `https://www.aitrainingpay.com/api/mcp`, which returns public role and platform data. No account, sign-in or API key is needed, and nothing is written anywhere: every tool is read-only. The server keeps standard request logs; see the [privacy policy](https://www.aitrainingpay.com/privacy). Don't put personal details such as your name or email into a search.

## How results are ordered

Roles come back best-paid first, by the pay each listing states. Some platforms pay AI Training Pay a referral bonus when someone signs up through its site; that never changes the order, and tool results contain no referral links. Pay figures are what listings state, not what anyone was paid. Full disclosure: https://www.aitrainingpay.com/disclosure

## Example prompts

- "Find remote AI training jobs for nurses that pay at least $60 an hour."
- "I have a PhD in chemistry and speak Spanish. What AI training work fits me?"
- "Is Mercor legit, and how does it pay?"
- "What AI training jobs were posted this week?"

## Support

hello@aitrainingpay.com · https://www.aitrainingpay.com/developers

The role data is CC BY 4.0 (https://www.aitrainingpay.com/open-data). This plugin's files are MIT licensed.
