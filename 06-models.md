[Vértice](README.md) / Field note 06 / Models

# What should a model have to prove?

*24–25 December 2026 · Comparing tools for different jobs*

We started with a familiar instinct. Find the strongest model that fits on the machine, then give it the hardest job we can think of.

The first useful comparison was much smaller. We needed someone to sort incoming material and sometimes decline to give an answer. We tried two sizes of Qwen and one Gemma model locally. Each saw the same 60 cases in three orders.

## A model can win one column and lose another

| Local model | Cases correct in all three orders | Valid response format | Correct decisions to abstain |
|---|---:|---:|---:|
| Qwen3.5 9B | 45 of 60 | 177 of 180 | 30 of 33 |
| Gemma 4 E4B | 50 of 60 | 180 of 180 | 27 of 33 |
| Qwen3.5 4B | 37 of 60 | 168 of 180 | 24 of 33 |

Gemma led on consistent answers and response format. The larger Qwen was better at declining when it should. We kept Gemma as a candidate for supervised sorting. Our simulation engine remained able to run without any of them.

This was a small, task-specific comparison. The repeated orders were three views of the same cases. No model was asked to manage capital.

## A hint hidden in the exercise

Later, we gave Gemma 18 paired tasks with and without a short memory. With memory it produced 15 usable proposals on the first attempt. Without memory it managed eight.

At first this looked like a reassuring result. Then we noticed the example in the memory also showed how to format a valid response. We had given one group of answers a better instruction manual.

A lesson can help someone express an idea without making the idea any better. We started measuring these separately.

## Choosing an old idea and inventing a new one

In a later experiment, the system supplied relevant lessons and we kept the example format consistent. All 288 local model responses were valid. The interesting numbers were elsewhere.

| On the simulated cases with a strong pattern | Reduction in prediction error against the same simple reference |
|---|---:|
| Gemma with relevant lessons | 15.3% |
| Programmed selector with the same lessons | 17.7% |

The programmed selector had the larger measured improvement. In the 72 responses with relevant memory, Gemma copied a method from the lesson collection 48 times. None of the 13 proposals classified as new beat the best existing lesson.

This leaves room for several interpretations. The set of allowed ideas was small. The system had already identified the relevant family of lessons. Thirteen new proposals tell us little about the full range of ideas the model might produce in a different setting.

So we split the job. Picking a known method and inventing one became different experiments. [Field note 02](02-memory.md) follows what happened when we stopped handing the agents the right family of lessons.

## What we borrowed from other projects

We read other teams' public work to find questions we had missed. These are our interpretations and design choices. We did not import their performance claims or run their systems as part of this comparison.

| Project we studied | Question it prompted at Vértice |
|---|---|
| [RD-Agent](https://github.com/microsoft/RD-Agent) | Does seeing the error from the last attempt improve the next idea? |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | Can a retrospective be tied to the exact decision and the time its outcome became known? |
| [FinMem](https://github.com/pipiku915/FinMem-LLM-StockTrading) | What evidence should make a lesson easier to recall, and what should retire it? |
| [FINSABER](https://github.com/waylonli/FINSABER) | Would the conclusion survive a wider range of periods and assets? |
| [TradeMemory](https://github.com/mnemox-ai/tradememory-protocol) | If the agent acts less often, how much improvement comes from simply skipping decisions? |

That last question helped us design a tougher competitor. A method without a library of lessons received the same chance to decline a decision. It changed a verdict.

## A small test for time travel

Suppose a colleague writes a note on Monday about an event whose outcome will only be known on Friday. By Wednesday the note exists, but its result cannot be part of Wednesday's evidence.

```python
def known_outcomes(records, today):
    return [name for name, written, resolved in records
            if written <= today and resolved is not None
            and resolved <= today]

notes = [("A", 1, 5), ("B", 2, 3), ("C", 2, None)]
assert known_outcomes(notes, 3) == ["B"]
assert known_outcomes(notes, 5) == ["A", "B"]
```

The example assumes the outcome is visible at the end of the numbered day. In real records, publication delays and later corrections make the distinction more demanding.

## The next question

We have drafted a contest in which models and automated searches receive equal opportunities to propose solutions. A duplicate or an unusable answer still uses an attempt. A separate program evaluates the selected ideas on fresh cases. The design includes problems where there is nothing useful to discover.

Writing down a contest does not settle whether we should run it yet. The earlier memory experiments remain failed, and this entry reports no winner for idea generation.

[← The day we rewrote the plan](05-plan.md) · [Journal index](README.md)
