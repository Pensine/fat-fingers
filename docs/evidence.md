# Evidence

How an idea becomes something we would believe, and where it usually dies.

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart TB
    I("Hypothesis"):::model --> K
    subgraph K ["Four questions, in this order"]
        direction LR
        T("Blind to<br>the future?"):::code --> O("Survives<br>objections?"):::model --> V("Holds on<br>sealed data?"):::code --> L("Better<br>than luck?"):::code
    end
    K --> A("Paper account<br>then verdict"):::out
    K -.-> X("Stopped<br>and counted"):::stop
    class K zone
    classDef model fill:#3347c4,stroke:#3347c4,color:#ffffff
    classDef code fill:#0f766e,stroke:#0f766e,color:#ffffff
    classDef stop fill:#b3353f,stroke:#b3353f,color:#ffffff
    classDef out fill:#5b6275,stroke:#5b6275,color:#ffffff
    classDef zone fill:transparent,stroke:#7d8597,stroke-width:1.5px,color:#7d8597
```

**A mechanism first.** The Researcher must say who is forced to buy or sell, and why the price has not absorbed it
already. The expected direction is written before the measurement.

**No reading the future.** The classic mistake in this field is to let a rule use information it could not have had. Code
checks every rule for it, and refuses the ones that cheat, even by accident.

**An opponent.** Before held-out data is touched, a separate model reads the hypothesis, the code and the results, and
argues why the rule will fail. The Researcher must answer or give up.

**A sealed window.** Recent data is closed to research. Looking at it often enough would be the same as training on it, so
each look is counted and limited.

## The more you try, the higher the bar

We simulated 200 imaginary labs. Each one tries 45 rules that are worthless by construction and keeps the luckiest.
Then we did the same with a rule that has a real edge. How often does the gate open?

```mermaid
%%{init: {"theme":"base","themeVariables":{"xyChart":{"backgroundColor":"transparent","titleColor":"#7d8597","xAxisLabelColor":"#7d8597","xAxisTitleColor":"#7d8597","xAxisTickColor":"#7d8597","xAxisLineColor":"#7d8597","yAxisLabelColor":"#7d8597","yAxisTitleColor":"#7d8597","yAxisTickColor":"#7d8597","yAxisLineColor":"#7d8597","plotColorPalette":"#0f766e"}},"xyChart":{"width":760,"height":260,"titleFontSize":17,"titlePadding":14,"xAxis":{"labelFontSize":15,"showTick":false,"showAxisLine":false},"yAxis":{"showLabel":false,"showTick":false,"showTitle":false,"showAxisLine":false}}}}%%
xychart-beta
    title "How often the gate opens"
    x-axis ["Luck, usual: 90 %", "Luck, strict: 0 %", "Edge, usual: 98 %", "Edge, strict: 60 %", " "]
    y-axis "Percent" 0 --> 100
    bar [90, 0, 98, 60, 0]
```

The usual test lets the lucky rule through nine times out of ten. A test that accounts for the number of attempts stops it.
It also turns away four real rules out of ten: that is the price, and we prefer to state it.

The lab does not let the agent report how many ideas it tried. Code counts them.

## Judged by time

A rule that passes runs on paper, next to a naive strategy and to simply holding the market. The verdict is *conclusive*
only if the advantage is larger than what chance could explain. Otherwise it is *not conclusive*, and the lab says how
much time is missing. Usually, years.

**The day of the check is fixed in advance.** Results move every night. Stop on the first good night, and luck will pass
for proof. We simulated rules with no edge, checked for a year against the usual 5 % threshold:

| When we look | Worthless rules that pass at least once |
|---|---|
| Every night | 22 in 100 |
| Once a month | 16 in 100 |
| Once a month, two passes in a row | 10 in 100 |

So from January 2027, each rule is read once a month, on the first, and a reading is never redone. It takes two passes in a
row to count. Luck is reduced, not removed. Our real test is stricter than the one simulated here.

Some effects repeat often enough to be judged faster. Their definition and direction are frozen, then they are tested
once, on events that had not happened yet. A confirmed effect is a clue, not a result: it still has to become a rule that
earns more than it costs, and take the same road as the others.

## Two pilots, two questions

A model that forecasts runs next to a recipe that never thinks, with the same starting capital, the same prices and the same
risk limits. Everything below was written on 26 December 2026, before its first forecast.

**Can it forecast?** Each probability is compared with a simple rival: how often that same market rose in the past over the same number of
days. Knowing that stocks often go up earns nothing. The question is whether markets rise more often when the pilot expects more
than usual. Every forecast counts, and the score is read only twice, after 120 days and after 365. We simulated what those readings can see:

| Right this often | Called skilled after 120 days | After a year |
|---|---|---|
| 50 % (no skill) | 2 to 3 in 100 | 2 to 3 in 100 |
| 53 % | 14 to 16 in 100 | 35 to 44 in 100 |
| 55 % | about 36 in 100 | 79 to 84 in 100 |

So silence after 120 days will not mean that it knows nothing. Even after a year, a small talent would often go unseen.

**We got this table wrong first.** The version published earlier on 26 December said 95 in 100 after a year for a pilot right 55 % of the time.
It assumed a fresh opinion every morning. Real opinions last for days, so forecasts repeat each other and prove less. Redone
properly, our first scoring rule, the Brier score, would have seen that talent only about one time in three. We changed the rule and corrected
the figures before the first forecast was written. The Brier score is still shown, without a verdict.

**Does it earn more than the recipe?**

- no conclusion before 365 days;
- the pilot is called better, or worse, only if the 95 % interval around its lead excludes zero;
- until then, the gap can be shown, never called a verdict.

Good forecasts that do not pay their costs would still be a failure. And even a good year would not prove talent: a system with no
edge at all has close to one chance in two of ending a year with a gain.

**No replay of the past.** A model may remember what happened next, so a test on old prices would flatter it. Only forecasts
written before the outcome count.

## A word on the Sharpe ratio

It divides the return by its ups and downs. Doubling a bet doubles the return and leaves the Sharpe ratio unchanged, which
is why we compare rules on it. Around 0 there is nothing. Above 2, we look for the error first.

## Standing on

- A. Lo (2002), [*The Statistics of Sharpe Ratios*](https://doi.org/10.2469/faj.v58.n4.2453).
- D. Bailey, M. López de Prado (2014), [*The Deflated Sharpe Ratio*](https://doi.org/10.3905/jpm.2014.40.5.094).
- B. Nosek et al. (2018), [*The preregistration revolution*](https://doi.org/10.1073/pnas.1708274114).
