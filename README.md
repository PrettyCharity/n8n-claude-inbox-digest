# n8n + Claude Inbox Digest

Daily AI digest of a busy inbox: n8n collects new emails, Claude classifies and summarises them, and a prioritised digest is posted to Slack or Microsoft Teams.

Scenario **S0** of a Claude + n8n learning plan focused on EU SME automation.

## Business problem

Knowledge workers in SMEs lose 1–2 hours a day triaging email. A short, prioritised digest each morning cuts that time and surfaces urgent items (customer complaints, invoices, deadlines) early.

| Metric | How it is measured |
|---|---|
| Minutes saved per day | Triage time before vs. after, self-reported for 2 weeks |
| Precision on "urgent" | Share of emails flagged urgent that really were (see `evals/`) |
| Cost per digest | Claude API tokens × price + hosting |

## Architecture

```mermaid
flowchart LR
    A[Schedule trigger<br/>07:30 daily] --> B[Gmail / IMAP<br/>emails since last run]
    B --> C[Code node<br/>strip signatures, trim bodies]
    C --> D[Claude<br/>classify + summarise]
    D --> E[Format digest]
    E --> F[Slack / Teams post]
    D -.-> G[(Run log<br/>tokens, cost)]
```

## Repository layout

| Path | Contents |
|---|---|
| `workflows/` | n8n workflow exports (JSON) |
| `prompts/` | Claude system prompt and output schema |
| `sample-data/` | Synthetic emails for testing (no real data) |
| `evals/` | Labelled test set and accuracy results |
| `docs/` | Screenshots, demo GIF, notes |

## Setup

1. Run n8n locally (Docker) or on n8n Cloud.
2. Copy `.env.example` to `.env` and fill in your values. Never commit `.env`.
3. In n8n, create credentials for Anthropic, Gmail (or IMAP) and Slack/Teams.
4. Import the workflow from `workflows/` and select your credentials.
5. Test with `sample-data/emails.json` before connecting a real inbox.

## Data protection (GDPR)

- Emails contain personal data. Use synthetic data while developing.
- Self-host n8n in an EU region and send only the text needed for the summary.
- Check your Anthropic data processing terms (DPA) before production use.

## Status

- [ ] Workflow built and exported
- [ ] Prompt tuned on sample data
- [ ] Eval: urgent-flag precision measured
- [ ] Demo GIF in `docs/`

## Licence

MIT, see [LICENSE](LICENSE).
