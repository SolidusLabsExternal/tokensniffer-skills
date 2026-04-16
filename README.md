# tokensniffer-api (Agent Skill)

An agent skill that gives AI agents deep knowledge of the [TokenSniffer REST API](https://tokensniffer.com) — covering token safety analysis, scam detection, and DeFi integration.

## What this skill does

When installed, this skill is injected into an agent's context whenever a task involves the TokenSniffer API. It provides:

- Full coverage of the `v2` REST API (tokens, addresses, chains, pairs, usage)
- `v3` webhooks (Enterprise)
- Authentication patterns, rate limits, and plan tier matrix
- Field-by-field explanations of the Get Token response
- Decision logic for `is_flagged`, `score`, `risk_level`, exploits, and contract flags
- Common workflows: quick safety checks, deep analysis, new token monitoring, deployer reputation, webhook alerting
- Error handling guidance (404 retries, 429 back-off, pending status polling)

## Skill file

[`SKILL.md`](./SKILL.md) is the main instruction file. It is structured for agent consumption — concise, example-heavy, and decision-oriented.

## Reference files

Detailed reference material the skill points agents to when they need to go deeper:

| File | Contents |
|---|---|
| `references/endpoints.md` | Full parameter lists and response schemas for every endpoint |
| `references/response-fields.md` | Every field in the Get Token response, described |
| `references/exploit-types.md` | What each exploit string (honeypot, hidden mint, etc.) means |
| `references/smell-tests.md` | All 26 Smell Test IDs, descriptions, and extra fields |
| `references/chains.md` | All chain IDs, aliases, supported DEXes and liquidity lockers |
| `references/webhooks.md` | Webhook management, event types, notification format, IP allowlist |

## Installation

```bash
npx skills install tokensniffer-api
```

## Usage trigger

The skill activates when an agent task involves any of:

- Calling any TokenSniffer endpoint
- Checking whether a token is a scam / rug / honeypot
- Integrating token safety scores into an application
- Interpreting Smell Test results, risk scores, or exploit flags
- Setting up webhooks for real-time scam alerts
- On-chain token metrics, rugpull detection, honeypot detection, or liquidity analysis via TokenSniffer
