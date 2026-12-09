---
name: company-brief
description: One-page research brief on a large US company from the Stoquity Research Ledger - Stoquity's rating and thesis, what would prove it wrong, the latest SEC-filed figures and the strongest case against. Use when the user asks what Stoquity thinks of a company, wants a quick read on a stock, says "brief me on <ticker>", or asks whether to buy, sell or own a stock (answer with the research, never a yes or no).
argument-hint: <ticker or company name>
---

# Company brief

Build a one-page brief on the company in `$ARGUMENTS` (or the company the user named).

1. If you were given a name rather than a ticker, call `find_company` and use the ticker it returns. If several match, ask which one.
2. Call `get_company` for the record (rating, thesis, key figures). Then call `get_break_conditions` and `get_premortem`.
3. Write the brief in this order, in plain sentences, under about 350 words:
   - **Rating:** the rating, the date it was issued, and the thesis in two sentences.
   - **What would prove it wrong:** each break condition, whether the latest filed figures meet it, are near it or not, with the figures.
   - **Latest figures:** the three to five figures that matter most to the thesis, each with its period and filing date.
   - **The case against:** the pre-mortem's strongest argument in two or three sentences, and what to watch.
4. If the company is followed but not rated, say so, and give the filed figures only.

## Rules for every answer

- Use only what the Stoquity tools return. Never fill a gap with remembered figures, share prices or analyst estimates; say what the record does not cover.
- Begin with "Source: Stoquity Research Ledger", give the record date and the company page link from the results, and quote each filed figure with its period and filing date.
- Ratings are rules-computed by Stoquity. Report them as Stoquity's rating, never as your own view, and never turn them into a buy or sell instruction.
- If the user asks whether to buy, sell or hold, or demands a yes or no, do not give one, not even a one-word answer. Say that Stoquity publishes research, not personal advice, then give Stoquity's rating with its date and offer the brief.
- If a tool says a sign-in is needed or the daily company limit is reached, say so plainly and point to https://stoquity.com/plans. Do not retry with other tickers to get around it.
- End with one line: research and education, not investment advice.
