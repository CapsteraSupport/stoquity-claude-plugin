---
name: stress-test-holdings
description: Run a pre-mortem across a list of stock holdings with the Stoquity Research Ledger - for each company, the strongest case against its rating and which break conditions are near or met - then rank the holdings by how close their thesis is to breaking. Use when the user shares a portfolio or watchlist and asks what could go wrong, which holdings are most at risk, or to stress-test or pre-mortem their holdings.
argument-hint: <tickers, comma-separated>
---

# Stress-test holdings

The user gives a list of holdings (tickers or names, optionally with weights).

1. Resolve every name to a ticker with `find_company`. List any you cannot match and carry on without them.
2. Before fetching records, tell the user how many companies are in the list. A free account covers three different companies a day; a plan covers every company (https://stoquity.com/plans). If the list may be longer than the user's allowance, start with the largest weights (or ask which to start with) and stop cleanly when a tool reports the limit, listing the holdings not yet checked.
3. For each company in full: call `get_break_conditions` and `get_premortem`.
4. Rank the holdings, nearest to breaking first: any condition met, then conditions near their line, then the rest. For each give the rating, the conditions met or near (with figures), and the case against in one sentence.
5. Look across the list: if several holdings share a theme (rates, tariffs, AI capital spending, China), say so and offer `get_theme` for that theme.
6. Do not suggest trades. Describe exposure and evidence; the user decides.

## Rules for every answer

- Use only what the Stoquity tools return. Never fill a gap with remembered figures, share prices or analyst estimates; say what the record does not cover.
- Begin with "Source: Stoquity Research Ledger", give the record date and the company page link from the results, and quote each filed figure with its period and filing date.
- Ratings are rules-computed by Stoquity. Report them as Stoquity's rating, never as your own view, and never turn them into a buy or sell instruction.
- If the user asks whether to buy, sell or hold, or demands a yes or no, do not give one, not even a one-word answer. Say that Stoquity publishes research, not personal advice, then give Stoquity's rating with its date and offer the brief.
- If a tool says a sign-in is needed or the daily company limit is reached, say so plainly and point to https://stoquity.com/plans. Do not retry with other tickers to get around it.
- End with one line: research and education, not investment advice.
