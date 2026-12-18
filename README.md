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
| **Models propose, code disposes** | No agent places an order or grades its own work. An adopted rule is run by ordinary code. |
| **Guardrails live in code, not in prompts** | A prompt asks. A function can say no. |
| **Every look at the data is paid for** | Held-out data has a budget, and each new idea raises the bar for all the others. |
| **Criteria come before results** | Dates and success conditions are written first. Later changes are dated and explained. |
| **Failures stay visible** | Dead ideas are kept, counted and shown. |

## Two floors

Finding rules is only half of a trading system. The goal of the whole system, written down on 18 December 2026: read the
state of each market, play the proven rules that suit it, whether prices rise or fall, and aim for about 10 % a year on
average without ever falling more than 15 % below its peak.

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart TB
    subgraph L ["Floor 1, the lab: running"]
        direction LR
        R("Researcher<br>writes rules"):::model --> G("Gates and<br>sealed data"):::code --> A("Paper account<br>checked monthly"):::code
    end
    E("Two checks<br>in a row"):::code
    subgraph P ["Floor 2, the pilot: being built"]
        direction LR
        W("Market<br>weather"):::code --> D("Pilot picks<br>and sizes rules"):::model --> H("Hourly guard<br>can cut"):::code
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

The lab is the first floor: it finds rules and proves them one by one. The second floor is a pilot. Only a rule that has
passed two monthly checks in a row enters its repertoire. Each day it reads the [market weather](docs/architecture.md#market-weather),
chooses which rules to play and how big, and a guard checks every hour and can cut the bets. What the pilot sees goes back
to the lab: a rule that disappoints in real conditions returns to the workshop.

A fixed-recipe pilot comes first, after the January verdict. An agent pilot will then run next to it and has to beat it.
This month we stopped an agent that traded on its own judgment: it did worse than the lab's best rule. An agent earns its
seat only by doing better than a recipe.

## Where it stands

```mermaid
%%{init: {"theme":"base","themeVariables":{"xyChart":{"backgroundColor":"transparent","titleColor":"#7d8597","xAxisLabelColor":"#7d8597","xAxisTitleColor":"#7d8597","xAxisTickColor":"#7d8597","xAxisLineColor":"#7d8597","yAxisLabelColor":"#7d8597","yAxisTitleColor":"#7d8597","yAxisTickColor":"#7d8597","yAxisLineColor":"#7d8597","plotColorPalette":"#3347c4"}},"xyChart":{"width":760,"height":260,"titleFontSize":17,"titlePadding":14,"xAxis":{"labelFontSize":15,"showTick":false,"showAxisLine":false},"yAxis":{"showLabel":false,"showTick":false,"showTitle":false,"showAxisLine":false}}}}%%
xychart-beta
    title "What is left at each step, 18 December 2026"
    x-axis ["50 distinct ideas", "20 sealed tests", "7 accounts judged", "0 conclusive", " "]
    y-axis "Count" 0 --> 55
    bar [50, 20, 7, 0, 0]
```

Eleven weeks after opening, the lab has tried 50 distinct ideas and spent 20 sealed tests. Seven paper accounts are under
judgment. **None is conclusive yet.** The next verdict is due on 15 January 2027, on criteria written in October. The accounts
keep running after it, and from January each rule is [checked once a month](docs/evidence.md#judged-by-time), on a date
fixed in advance.

This is what a strict process looks like from the inside. In November we audited the first 13 rules to reach sealed data:
their average [Sharpe ratio](docs/evidence.md#a-word-on-the-sharpe-ratio) was 1.05 on the data used to find them, and
−0.08 on data they had never seen. We kept the result and tightened the gates.

## What this does not establish

- **No profitable method has been found.** If that is still true at the end, it will be the result.
- **The pilot does not exist yet.** Its 10 % is a goal written in advance, not a result.
- **Three months cannot prove much.** We said in November that the January verdict would probably not conclude.
- **Models may remember part of the past.** Only accounts running on prices nobody knew yet are free of that doubt.
- **One lab, one family of models** (Claude), and no outside replication yet.

## What is public, and what is not

This repository explains the design and the reasoning. The engine, the prompts, the exact settings, the data pipeline and
the ideas still being tested are private. For a technical conversation, open an issue.

## Related work

Fat Fingers is a sister project of [Souvenance](https://github.com/Pensine/souvenance.me), a personal memory that must
prove every entry. Same conviction, different subject: the model proposes, the code checks.

Where [TradingAgents](https://arxiv.org/abs/2412.20138) puts a model behind each trade, here models write rules and code
runs them. We do not claim to be the first or the only lab of this kind.

<sub>Research and education only. Nothing here is investment advice. Text and diagrams © 2026 Pensine, see [LICENSE](LICENSE).</sub>
