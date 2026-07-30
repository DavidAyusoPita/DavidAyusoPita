## David Ayuso Pita

Computer Science engineer (Universidad Carlos III de Madrid, 2026). I work on market data —
pulling it, modelling it, and turning it into a conclusion someone can act on. Interested in
data and quantitative analysis roles in finance.

### What I'm working on

**[funding-carry-analysis](https://github.com/DavidAyusoPita/funding-carry-analysis)** —
*How much of a delta-neutral funding-rate carry survives execution costs?*

Two years of public funding data across four perpetual venues, three centralised and one on-chain.
The cross-venue spread turns out to be a real structural bias rather than noise — but its level
mean-reverts within hours, while a single round trip needs over a hundred hours to repay itself.

So the rule the signal invites loses 9–15% a year, and the rule that barely trades makes 2.7–5.4%.

[![Cumulative net return by decision rule](https://raw.githubusercontent.com/DavidAyusoPita/funding-carry-analysis/main/figures/strategies.png)](https://github.com/DavidAyusoPita/funding-carry-analysis)

The write-up states its cost assumptions, tests them across four execution profiles, and is
explicit about what the analysis does **not** capture — liquidation risk above all.

Behind the analysis sits a live implementation of the same strategy: an automated cross-venue
system that sizes, opens and monitors both legs, with its own margin and liquidation controls.
That system is private; the published analysis uses public data only.

### Tools

`Python` (pandas, numpy, matplotlib) · `SQL` · `Excel` modelling · `Git` · `Linux` · `QGIS`

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/david-ayuso-pita-306879207) · Madrid, Spain · Spanish (native), English (advanced)
