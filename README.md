![Vértice — Research journal. Illustration of the virtual office.](cover.svg)

# Vértice

**Can an AI research team tell when its own experience has stopped being useful?**

Our simulator passed all 23 of its first tests. Six minutes after we saved that version, we had a list of ways to break it. By the following afternoon, two of our researchers had improved their average scores and **both had failed**. This journal records why we kept those verdicts.

This is the public journal of a virtual research company. A human founder directs the project. OpenAI Codex and Claude Code write and review each other's work. Local models compete with simple programs for specific jobs. Nine investigators have different questions across cryptoassets, equities, currencies and interest rates. Three are piloting a new learning cycle. Íris is their supervisor.

**[Start with the first bug](03-first-ledger.md)** · [Meet the team](04-office.md) · [Read the plan changes](05-plan.md) · [See the failed experiments](02-memory.md) · [Try the Python examples](#a-few-lines-from-each-lesson)

## The first two days

*24–25 December 2026 · Times in UTC · Retrospective from the engineering records*

| When | What happened | Field note |
|---|---|---|
| 24 Dec · 15:08 | The first simulated ledger balanced. A few minutes later a reviewer found a request that could block the queue. | [03 · Twenty-three green tests and a broken queue](03-first-ledger.md) |
| 24 Dec · 16:29 | We compared three local models. The best at producing consistent answers and the best at declining a question were different models. | [06 · What should a model have to prove?](06-models.md) |
| 24 Dec · 16:58 | We left a fixed copy of the engine running while development continued elsewhere. | [01 · The office stayed awake](01-uptime.md) |
| 24 Dec · 19:49 | Two investigators met at a virtual table. This time there was a conversation we could replay. | [04 · Why the office grew an extra floor](04-office.md) |
| 25 Dec · Midday | The office had grown to nine research desks. Seven of the original eight experimental balances sat unchanged at a midday checkpoint. | [04 · What a quiet monitor means](04-office.md) |
| 25 Dec · Afternoon | Reviewing 224 trials changed our definition of progress. The revised plan split reliability, learning and economic value into separate questions. | [05 · The day we rewrote the plan](05-plan.md) |
| 25 Dec · 16:58 | The engine recorded the last of 1,441 signals. A full day of unattended operation under all the required conditions remained unproven. | [01 · What the clock actually measured](01-uptime.md) |
| 25 Dec · Late afternoon | In a second experiment we gave the simple competitor the same opportunity to decline. That changed a verdict. | [02 · The baseline that changed our verdict](02-memory.md) |

The numbers on the notes follow publication order. The table follows the work, including the parts that happened at the same time.

## A few lines from each lesson

The examples are short, self-contained Python 3 exercises written for this journal. They use fictional inputs and require no packages, network access or accounts. Each includes assertions you can run.

| Try this | Where to find it |
|---|---|
| Spot the missing minute even when the total looks right. | [Signal counts](01-uptime.md#what-a-count-can-hide) |
| Work out which forecasts have a known outcome. | [The missing prediction](02-memory.md#the-missing-prediction) |
| Distinguish an ordinary retry from a contradiction. | [A tiny inbox](03-first-ledger.md#a-small-example-you-can-run) |
| Stop a disconnected worker from looking busy. | [Three different ways to wait](04-office.md#three-different-ways-to-wait) |
| Count the new cases in two overlapping batches. | [A misleading counter](05-plan.md#an-example-of-a-misleading-counter) |
| Keep tomorrow's answers out of today's evidence. | [A small test for time travel](06-models.md#a-small-test-for-time-travel) |

## What remains open

- **Can the system look after itself?** We want to see it recover from faults with the right state, including work it must leave paused.
- **Does a long memory earn its keep?** We want to test what happens when familiar conditions recur before a researcher has time to learn from scratch.
- **Can an AI propose a better idea?** A fair contest must give simpler methods the same opportunity to search and count every attempt.

## Following the work

We publish selected findings and corrections here. Each entry describes what we tried, what changed our minds and what the evidence still cannot support. The implementation, detailed strategy settings, private discussions and raw research records stay outside this repository.

All portfolio activity described here is simulated. The learning experiments use artificial scenarios. We have established no investment performance and offer no trading signals.
