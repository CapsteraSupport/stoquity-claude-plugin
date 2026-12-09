---
name: watchlist-review
description: Review what changed across a watchlist of US companies since a date with the Stoquity Research Ledger - rating changes, forecasts settled and whether they were right, break conditions met, and restated figures. Use when the user asks what is new on their watchlist, for a weekly review, or what changed since they last looked.
argument-hint: <tickers> since <YYYY-MM-DD>
---

# Watchlist review

1. Get the tickers and the start date. If no date is given, use seven days ago and say so.
2. Resolve names with `find_company`. Mind the daily company limit: a free account covers three different companies a day, so if the list is longer, ask which to review first and stop cleanly when a tool reports the limit, listing the companies not yet reviewed.
3. Call `what_changed` for each company from the start date.
4. Report newest first, grouped by company, leading with the companies where something material happened: a rating change, a condition met, or a forecast settled. One line each for companies with no change.
5. For settled forecasts, say whether each was right and which model came closest.
6. Finish with the next reports due from the watchlist, using `get_calendar` for the coming two weeks, and offer the `earnings-prep` workflow for any of them.

## Rules for every answer

- Use only what the Stoquity tools return. Never fill a gap with remembered figures, share prices or analyst estimates; say what the record does not cover.
- Begin with "Source: Stoquity Research Ledger", give the record date and the company page link from the results, and quote each filed figure with its period and filing date.
- Ratings are rules-computed by Stoquity. Report them as Stoquity's rating, never as your own view, and never turn them into a buy or sell instruction.
- If the user asks whether to buy, sell or hold, or demands a yes or no, do not give one, not even a one-word answer. Say that Stoquity publishes research, not personal advice, then give Stoquity's rating with its date and offer the brief.
- If a tool says a sign-in is needed or the daily company limit is reached, say so plainly and point to https://stoquity.com/plans. Do not retry with other tickers to get around it.
- End with one line: research and education, not investment advice.
