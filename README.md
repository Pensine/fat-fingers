# Fat Fingers

**An autonomous research lab for financial markets, built to doubt its own discoveries.**

Language-model agents read, invent trading rules and attack each other's ideas. Plain code decides what counts as
evidence. Everything runs on paper accounts, at real market prices. No real money has ever been involved.

[Visit the lab](https://fatfingers.souvenance.me) · [Architecture](docs/architecture.md) · [Evidence](docs/evidence.md) · [Lessons](docs/lessons.md)

## The intelligence is free. The proof is not.

A tireless agent is an excellent machine for producing false discoveries. Try enough ideas on the same history and some
will look brilliant by chance. Better prompts do not fix that.

So the question behind this lab is not *can an AI find rules that win?* It is *can anyone believe the rules it finds?*

## The system in one picture

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart TB
    subgraph P ["Models propose"]
        direction LR
        K("Readers<br>papers and news"):::model --> R("Researcher<br>writes the rule"):::model
        R <--> C("Challenger<br>attacks it"):::model
    end
    subgraph D ["Code decides"]
        direction LR
        S("Sandbox"):::code --> V("Sealed data"):::code --> G("Statistical gate"):::code --> A("Paper account"):::code --> J("Verdict"):::code
    end
    P --> D
    class P,D zone
    D --> W("Public site<br>read only"):::out
    classDef model fill:#3347c4,stroke:#3347c4,color:#ffffff
    classDef code fill:#0f766e,stroke:#0f766e,color:#ffffff
    classDef stop fill:#b3353f,stroke:#b3353f,color:#ffffff
    classDef out fill:#5b6275,stroke:#5b6275,color:#ffffff
    classDef zone fill:transparent,stroke:#7d8597,stroke-width:1.5px,color:#7d8597
```

| Principle | In practice |
|---|---|
| **Models propose, code disposes** | No agent places an order or grades its own work. Rules are run by ordinary code. The one model that takes a view on markets writes probabilities: code turns them into bets, inside limits it cannot change. |
| **Guardrails live in code, not in prompts** | A prompt asks. A function can say no. |
| **Every look at the data is paid for** | Held-out data has a budget, and each new idea raises the bar for all the others. |
| **Criteria come before results** | Dates and success conditions are written first. Later changes are dated and explained. |
| **Failures stay visible** | Dead ideas are kept, counted and shown. |

## Two floors

Finding rules is only half of a trading system. The other half decides what to do with them today. The goal of
the whole system, written down on 18 December 2026: read the state of each market, play the rules that suit it, whether prices rise or fall, and aim for about 10 % a year on
average without ever falling more than 15 % below its peak.

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart TB
    subgraph L ["Floor 1, the lab: running"]
        direction LR
        R("Researcher<br>writes rules"):::model --> G("Gates and<br>sealed data"):::code --> A("Paper account<br>checked monthly"):::code
    end
    E("Living rules,<br>not proven yet"):::out
    subgraph P ["Floor 2, twin pilots: practice runs"]
        direction LR
        T("Witness<br>fixed recipe"):::code --> H("Same risk<br>limits"):::code
        W("Pilot<br>forecasts"):::model --> Z("Code sizes<br>the bets"):::code --> H
        H --> O("Sealed<br>order log"):::code
    end
    B("Disappoints?<br>Back to the lab"):::stop
    L --> E --> P --> B
    class L,P zone
    classDef model fill:#3347c4,stroke:#3347c4,color:#ffffff
    classDef code fill:#0f766e,stroke:#0f766e,color:#ffffff
    classDef stop fill:#b3353f,stroke:#b3353f,color:#ffffff
    classDef out fill:#5b6275,stroke:#5b6275,color:#ffffff
    classDef zone fill:transparent,stroke:#7d8597,stroke-width:1.5px,color:#7d8597
```

The lab is the first floor: it finds rules and tests them one by one. The second floor is a pair of twin pilots, on paper
accounts. Think of a racing team: the lab is the factory, and a pilot takes the car out.

- **The witness** is plain code. Every night it plays all the living rules with a fixed recipe and never changes its mind.
- **The pilot** is a language model that forecasts, then acts. Every weekday morning it reads what the factory prepared: the
  lab's rules and what they want to hold, classic trading rules measured on our own prices, the
  [market weather](docs/architecture.md#market-weather), the news, and its own past mistakes. It then writes the probability that each market
  will rise. It may follow a rule or go against it. [Code turns those numbers into bets](docs/architecture.md#a-pilot-that-writes-numbers).

Same starting capital, same real prices, same risk limits. The gap between the two curves measures what reasoning adds to a recipe.
[We wrote in advance](docs/evidence.md#two-pilots-two-questions) that we will conclude nothing on it before a full year.

**Why let a model take a view again?** Agents that traded freely lost here, twice. The last one, stopped this month, closed six
trades in six weeks and never put a number on its ideas, so there was nothing to learn from it. This pilot must write many forecasts,
each one sealed before the outcome is known, and it never chooses the size of a bet. If its numbers turn out to be worth nothing, its
bets shrink to zero by themselves.

These are practice runs. The witness plays the lab's living rules, not only proven ones, because no rule is proven yet. Two
monthly checks passed in a row remain the mark of a proven rule.

## A wide field

The lab looks for forced buyers and sellers wherever they are: crypto, US funds and stocks, volatility, prediction markets.
Since 24 December 2026 it also covers 117 funds and commodities listed in Europe, tracking markets around the world, played
the way a private investor would have to: no borrowed money, no short selling, higher fees. A rule found in one market can be tried in another.
Some survive the trip. Those that lived on short selling do not.

## Where it stands

```mermaid
%%{init: {"theme":"base","themeVariables":{"xyChart":{"backgroundColor":"transparent","titleColor":"#7d8597","xAxisLabelColor":"#7d8597","xAxisTitleColor":"#7d8597","xAxisTickColor":"#7d8597","xAxisLineColor":"#7d8597","yAxisLabelColor":"#7d8597","yAxisTitleColor":"#7d8597","yAxisTickColor":"#7d8597","yAxisLineColor":"#7d8597","plotColorPalette":"#3347c4"}},"xyChart":{"width":760,"height":260,"titleFontSize":17,"titlePadding":14,"xAxis":{"labelFontSize":15,"showTick":false,"showAxisLine":false},"yAxis":{"showLabel":false,"showTick":false,"showTitle":false,"showAxisLine":false}}}}%%
xychart-beta
    title "What is left at each step, 24 December 2026"
    x-axis ["58 distinct ideas", "22 sealed tests", "7 accounts judged", "0 conclusive", " "]
    y-axis "Count" 0 --> 64
    bar [58, 22, 7, 0, 0]
```

As of 24 December 2026, the lab has tried 58 distinct ideas and spent 22 sealed tests. Seven paper accounts are under
judgment. **None is conclusive yet.** The next verdict is due on 15 January 2027, on criteria written in October. The accounts
keep running after it, and from January each rule is [checked once a month](docs/evidence.md#judged-by-time), on a date
fixed in advance.

This is what a strict process looks like from the inside. In November we audited the first 13 rules to reach sealed data:
their average [Sharpe ratio](docs/evidence.md#a-word-on-the-sharpe-ratio) was 1.05 on the data used to find them, and
−0.08 on data they had never seen. We kept the result and tightened the gates.

## What this does not establish

- **No profitable method has been found.** If that is still true at the end, it will be the result.
- **The pilots prove nothing yet.** The forecasting pilot starts on 28 December 2026, and the rules are still on trial. The 10 % is a goal written in advance, not a result.
- **It is not ready for real money.** That question will not be opened before twelve full months of record.
- **Three months cannot prove much.** We said in November that the January verdict would probably not conclude.
- **Models may remember part of the past.** Only accounts running on prices nobody knew yet are free of that doubt.
- **One lab, one family of models** (Claude), and no outside replication yet.

## What is public, and what is not

This repository explains the design and the reasoning. The engine, the prompts, the exact settings, the data pipeline and
the ideas still being tested are private. For a technical conversation, open an issue.

## Related work

Fat Fingers is a sister project of [Souvenance](https://github.com/Pensine/souvenance.me), a personal memory that must
prove every entry. Same conviction, different subject: the model proposes, the code checks.

Where [TradingAgents](https://arxiv.org/abs/2412.20138) puts a model behind each trade, here models write rules and
probabilities, and code does the rest. We do not claim to be the first or the only lab of this kind.

<sub>Research and education only. Nothing here is investment advice. Text and diagrams © 2026 Pensine, see [LICENSE](LICENSE).</sub>
