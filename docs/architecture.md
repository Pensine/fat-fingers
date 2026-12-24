# Architecture

A small system on purpose: one shared server, Python, SQLite, scheduled jobs. No agent framework, no vector database.
The research lab is about 30,000 lines of code, with nearly 1,000 automated tests.

## Models where judgment helps, code everywhere else

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart LR
    subgraph M ["A few sessions a day"]
        direction TB
        M1("Read<br>and invent"):::model ~~~ M2("Object"):::model ~~~ M3("Build<br>and explain"):::model
    end
    N[("Notebook<br>keeps it all")]:::out
    subgraph C ["All the time"]
        direction TB
        C1("Collect<br>and replay"):::code ~~~ C2("Count<br>and refuse"):::code ~~~ C3("Judge<br>and publish"):::code
    end
    M <--> N
    N <--> C
    class M,C zone
    classDef model fill:#3347c4,stroke:#3347c4,color:#ffffff
    classDef code fill:#0f766e,stroke:#0f766e,color:#ffffff
    classDef stop fill:#b3353f,stroke:#b3353f,color:#ffffff
    classDef out fill:#5b6275,stroke:#5b6275,color:#ffffff
    classDef zone fill:transparent,stroke:#7d8597,stroke-width:1.5px,color:#7d8597
```

Anything that can be a function is a function. Each agent starts with no memory of its earlier sessions: what it knows
comes from the notebook. A crash loses a summary, not the work.

## Separate roles, separate powers

Roles are defined by what they can touch, not by personality. The question for each one is: *what is the worst it can do
if it is wrong, or if a page it reads tries to give it orders?*

| Role | Does | Cannot |
|---|---|---|
| **Keeper, Hunter** | Read papers, theses and news; suggest hypotheses | Run a test or touch an account |
| **Researcher** | Writes hypotheses and rules | Change the engine or the gates |
| **Challenger** | Argues why a rule will fail | Do anything else: it has no tools |
| **Manager** | Opens and closes paper accounts, declares dead ends | Bypass a gate |
| **Builder** | Adds data, fixes defects | Touch the protocol or merge its own code |
| **Reporter** | Explains the day in plain language | Introduce a figure that is not in the source |
| **Pilot** | Turns each rule's bet up or down, once a night | Add a rule, choose an asset, place an order, or go past the risk limits |

Text from the outside world is treated as data. It is never an instruction, and never a proof.

## A pilot with a short leash

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart TB
    W("Weather and<br>rule records"):::code --> D("Pilot answers<br>with a few numbers"):::model
    D --> K
    subgraph K ["Code has the last word"]
        direction LR
        V("Valid<br>answer?"):::code --> L("Risk<br>limits"):::code --> O("Orders<br>sealed"):::code
    end
    K -.-> F("No valid answer:<br>back to the recipe"):::stop
    class K zone
    classDef model fill:#3347c4,stroke:#3347c4,color:#ffffff
    classDef code fill:#0f766e,stroke:#0f766e,color:#ffffff
    classDef stop fill:#b3353f,stroke:#b3353f,color:#ffffff
    classDef out fill:#5b6275,stroke:#5b6275,color:#ffffff
    classDef zone fill:transparent,stroke:#7d8597,stroke-width:1.5px,color:#7d8597
```

The pilot has no tools. It reads a short file and answers with one multiplier per rule and a reason. Code checks the answer,
applies the same limits as for the witness, and writes the orders. If the model is silent or wrong, the account keeps running:
last decision first, then the recipe.

**Every order is written before its outcome is known**, and sealed to the one before it. Change a single past order and every
seal after it breaks. A seal seen on a given day is enough to check later that nothing before it was rewritten.

**Old prices are refused.** A frozen price looks like a calm market. Code tells the two apart, blocks new orders on that market
and raises an alert.

## Code written by a model, merged by a rule

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart TB
    Q("Builder<br>writes a change"):::model --> K
    subgraph K ["Code checks, in an isolated copy"]
        direction LR
        S("Allowed<br>scope?"):::code --> T("Protected<br>parts intact?"):::code --> U("Tests<br>pass?"):::code
    end
    K --> M("Merged<br>can be undone"):::out
    K -.-> X("Refused"):::stop
    class K zone
    classDef model fill:#3347c4,stroke:#3347c4,color:#ffffff
    classDef code fill:#0f766e,stroke:#0f766e,color:#ffffff
    classDef stop fill:#b3353f,stroke:#b3353f,color:#ffffff
    classDef out fill:#5b6275,stroke:#5b6275,color:#ffffff
    classDef zone fill:transparent,stroke:#7d8597,stroke-width:1.5px,color:#7d8597
```

The Builder writes the change. It never decides whether the change goes in. This is acceptable here because the scope is
narrow, every merge can be undone, and the accounts are on paper.

## A one-way window

```mermaid
%%{init: {"theme":"base","themeVariables":{"useGradient":false,"dropShadow":"none","lineColor":"#7d8597","textColor":"#7d8597","titleColor":"#7d8597","primaryColor":"#3347c4","primaryTextColor":"#ffffff","primaryBorderColor":"#3347c4","clusterBkg":"transparent","clusterBorder":"#7d8597","edgeLabelBackground":"transparent"},"flowchart":{"curve":"basis","nodeSpacing":38,"rankSpacing":46,"padding":14}}}%%
flowchart TB
    N[("Notebook")]:::out --> K
    subgraph K ["Before anything goes out"]
        direction LR
        F("Allow-list"):::code --> X("Cleaning"):::code --> Q("Second<br>check"):::code
    end
    K --> P("Public site"):::out
    K -.-> O("Nothing<br>goes out"):::stop
    class K zone
    classDef model fill:#3347c4,stroke:#3347c4,color:#ffffff
    classDef code fill:#0f766e,stroke:#0f766e,color:#ffffff
    classDef stop fill:#b3353f,stroke:#b3353f,color:#ffffff
    classDef out fill:#5b6275,stroke:#5b6275,color:#ffffff
    classDef zone fill:transparent,stroke:#7d8597,stroke-width:1.5px,color:#7d8597
```

The public site reads a static file and has no way back to the lab. New information stays private until someone adds it to
the list. If anything looks wrong, the last good version stays online.

## Market weather

Every night, code reads 35 markets in seven families: stocks around the world, bonds, currencies, metals, energy, farm goods
and crypto. Each market gets one of six states, its direction over the past month crossed with how agitated it is compared
with its own past year.

| | Calm | Agitated |
|---|---|---|
| **Rising** | Sun | Wind |
| **Falling** | Overcast | Storm |
| **No direction** | Fog | Showers |

The public site shows them as the weather over Fat Moon. The sky of the whole moon is a vote in which each family weighs the
same, so that a family of ten markets does not drown out a family of three. Only the name of each state goes out: the
measures and thresholds stay private. The pilot reads the same weather before each decision.
