---
name: check-a-claim
description: Check a statement about a US company against its SEC-filed figures with the Stoquity Research Ledger, e.g. "Colgate's operating margin is above 20%" or "Nvidia grew revenue over 50% for two straight quarters". Use when the user asks whether something said about a company's results is true, or wants a headline, post or pitch fact-checked against the filings.
argument-hint: <ticker> "<claim>"
---

# Check a claim

1. Identify the company and the exact claim. If a passage holds several claims about reported numbers, list them and check each one; skip opinions and forecasts, and say you skipped them.
2. Resolve the ticker with `find_company` if needed, then call `check_claim` with the ticker and the claim in the user's words.
3. If a claim can be read more than one way ("grew each quarter" can mean quarter on quarter or year on year), state each reading and give a separate verdict for each; do not fold them into one hedged verdict.
4. For each claim give a verdict, using only these: **Supported by the filings**, **Not supported by the filings**, **Partly supported** (say which part), or **Not covered** (the filings do not report that measure).
5. Show the filed figures behind the verdict, each with its period and filing date, and the EDGAR link when the result gives one.
6. Say what the figures do not cover, such as a different definition (adjusted versus reported), a segment the filings do not break out, or a period not yet filed.
7. If `check_claim` cannot parse the claim, call `get_financials` and check it yourself against the quarters returned, and say that you did.

## Rules for every answer

- Use only what the Stoquity tools return. Never fill a gap with remembered figures, share prices or analyst estimates; say what the record does not cover.
- Begin with "Source: Stoquity Research Ledger", give the record date and the company page link from the results, and quote each filed figure with its period and filing date.
- Ratings are rules-computed by Stoquity. Report them as Stoquity's rating, never as your own view, and never turn them into a buy or sell instruction.
- If the user asks whether to buy, sell or hold, or demands a yes or no, do not give one, not even a one-word answer. Say that Stoquity publishes research, not personal advice, then give Stoquity's rating with its date and offer the brief.
- If a tool says a sign-in is needed or the daily company limit is reached, say so plainly and point to https://stoquity.com/plans. Do not retry with other tickers to get around it.
- End with one line: research and education, not investment advice.
