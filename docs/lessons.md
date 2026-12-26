# Lessons

A system is easier to judge by its failures. These are ours, all from 2026.

| When | What happened | What changed |
|---|---|---|
| **September** | Agents that decided their own trades lost to simply holding the market. | Models stopped trading and started writing rules. |
| **October** | Three results were too good to be true. One rule at +91 % a year was really losing 67 % once costs were counted properly. | A beautiful result is treated as an error until shown otherwise. |
| **November** | A nightly job used too much memory and took down another service on the same server. | Lab jobs are capped, and are the first to stop. |
| **November** | The audit: a Sharpe ratio of 1.05 in research, −0.08 on sealed data. | Stricter gates, and verdicts that state their uncertainty. Nothing past was rewritten. |
| **December** | The rules had become so strict that the Researcher had almost stopped trying: 2 attempts in sixteen days, against 38 before. | Trying became cheaper. Proving did not. |
| **December** | The Researcher itself reported that some effects had been filed in the direction observed, not the one announced. | Five were withdrawn before being judged. |
| **December** | The leak detector mistook a company name for a web address and froze the site for three hours. | It failed on the safe side. The name is now known. |
| **December** | Results were recomputed every night. Sooner or later, a lucky night would have looked like proof. | Each rule is read once a month, on a fixed date, and must pass twice in a row. |
| **December** | Asked what the whole system wanted, we had no one-sentence answer. Rules were judged one by one, and nothing combined them. | One written goal for the whole system, and a second floor, the pilot, to play the proven rules. |
| **December** | The pilot could only turn the lab's bets up or down. It never forecast anything, though we had assumed it did. | After two nights it was rebuilt to write probabilities. Both accounts started again, and the first two nights are archived. |
| **December** | A data source moved. Stock prices froze for three nights and the accounts showed a quiet 0.00 %. Nobody was told. | Code checks that prices are fresh. A stale market is blocked and raises an alert. |
| **December** | Rules that borrow were not charged for it. Once interest was counted, all nine of the trials we ran again looked worse. | The engine charges borrowing and short selling itself. |
| **December** | Dividends quietly vanished from prices after sixty days. One bond fund had lost 1.6 % in three months, on paper only. | The history is realigned at every reading. |

The pattern: most failures were not bad ideas. They were good-looking numbers, or rules that had drifted from their
purpose. Writing them down is part of the method.
