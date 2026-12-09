# Stoquity for Claude

Research large US companies from the Stoquity Research Ledger inside Claude.

## Install

**Claude (web and desktop):** download https://stoquity.com/claude/stoquity.zip, open Customize, then Plugins, choose Add, then Upload plugin, and pick the zip. Then connect the Stoquity connector from the plugin's page.

**Claude Code:**

```
/plugin marketplace add https://stoquity.com/claude/marketplace.json
/plugin install stoquity@stoquity
```

Or from this repository:

```
/plugin marketplace add CapsteraSupport/stoquity-claude-plugin
/plugin install stoquity@stoquity
```

Then run `/mcp` and sign in to Stoquity.

## What it adds

This plugin connects Claude to Stoquity's read-only research server (`https://stoquity.com/mcp/account`) and adds five research workflows:

| Skill | What it does |
|---|---|
| `company-brief` | One company on a page: rating, what would prove it wrong, latest filed figures, the case against |
| `earnings-prep` | What to watch before a company reports: open forecasts, conditions near their line, the bear case |
| `stress-test-holdings` | A pre-mortem pass over a list of holdings, worst exposure first |
| `check-a-claim` | Tests a statement about a company against its SEC-filed figures |
| `watchlist-review` | What changed across a watchlist since a date |

Claude asks you to sign in the first time it uses the server. Signing in is an email link; a new email makes a free account that covers every company tool for three companies a day. Plans: https://stoquity.com/plans.

Research and education, not investment advice. Privacy: https://stoquity.com/privacy. Help: https://stoquity.com/claude.

## Tests

`evals/` holds a `claude plugin eval` suite: one case per workflow, plus a request for a yes-or-no buy call and a claim the filings do not cover. A stand-in for the Stoquity server answers from responses recorded from the live server (`evals/mocks/stoquity`), so the suite needs no sign-in.

```
claude plugin eval . --ablation none --judge-model sonnet
```

