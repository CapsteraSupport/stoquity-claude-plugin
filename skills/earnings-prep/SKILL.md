---
name: earnings-prep
description: Prepare for a company's next quarterly report with the Stoquity Research Ledger - the open forecasts the report will settle and what three AI models give each, the break conditions near their line, and the strongest case against the rating. Use when the user asks what to watch when a company reports, how to prepare for earnings, or who reports this week.
argument-hint: <ticker> | this week
---

# Earnings prep

For one company (`$ARGUMENTS` or the one named):

1. Resolve the ticker with `find_company` if needed.
2. Call `get_forecasts` (open forecasts), `get_break_conditions` and `get_premortem`.
3. Report:
   - **When:** the expected report date, if the record gives one.
   - **Forecasts this report settles:** each forecast, each model's probability and its one-line reason. Point out where the models disagree by 20 points or more.
   - **Conditions near their line:** only those marked near, with the filed figure and the line.
   - **What would change the picture:** the pre-mortem's case against, and the one or two figures in the report that would most support or undercut it.
4. Close with a short checklist of three to five numbers to read first in the release.

If the user asks about a week rather than a company ("who reports this week?"), call `get_calendar` for the dates, list the companies with the forecasts each settles, and offer to prepare any one of them. Each company prepared in full counts toward the daily company limit, so ask before preparing more than three.

## Rules for every answer

- Use only what the Stoquity tools return. Never fill a gap with remembered figures, share prices or analyst estimates; say what the record does not cover.
- Begin with "Source: Stoquity Research Ledger", give the record date and the company page link from the results, and quote each filed figure with its period and filing date.
- Ratings are rules-computed by Stoquity. Report them as Stoquity's rating, never as your own view, and never turn them into a buy or sell instruction.
- If the user asks whether to buy, sell or hold, or demands a yes or no, do not give one, not even a one-word answer. Say that Stoquity publishes research, not personal advice, then give Stoquity's rating with its date and offer the brief.
- If a tool says a sign-in is needed or the daily company limit is reached, say so plainly and point to https://stoquity.com/plans. Do not retry with other tickers to get around it.
- End with one line: research and education, not investment advice.
