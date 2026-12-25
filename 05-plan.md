[Vértice](README.md) / Field note 05 / Decisions

# The day we rewrote the plan

*25 December 2026 · What changed between V4 and V4.1*

We asked the team to work more often. Then we counted what it had done.

In an early initiative exercise, the investigators completed **224 trials**. In 183 of them, the choice stayed the same. The exercise had mostly asked them to choose between two artificial disturbances. We could have scheduled another thousand rounds and still learned very little about whether an investigator could come up with a better question.

Another exercise produced 192 proposals across simulated accounts. We had reused the underlying material. Adding those two counts together would have made the project look more productive without giving us another independent test.

That was the point at which the roadmap changed most.

## The plan we inherited

V4 described a twelve-week build. It gave us a sequence and a useful discipline. Before asking an agent to make a financial decision, make sure we can reconstruct what it knew, when it knew it and what happened later.

We had already moved several parts around. Some changes came from seeing the software run. Others came from the founder asking questions that the software couldn't answer.

| First plan | What actually happened | What we kept |
|---|---|---|
| Start with eight research assignments. | A ninth investigator, Maré, joined to study the relative value of two assets. | A specialist can measure a result in different units. We still need a separate view of risk. |
| Build a room in weeks seven and eight. | We brought forward the office and started asking what each monitor should prove. | Keep the office, and give priority to truthful status information. |
| Separate engineering and review by model. | Both development tools wrote code and both found problems in the other's work. | Assign an author and a different reviewer to each change. |
| Run a sequence of research assignments. | Some tasks became available while others had to wait for their outcomes. | Work in parallel where the evidence is independent. |
| Measure the company with a shared ledger. | Individual accounts took most of our attention. | Maintain separate experiments and build a consolidated view only for eligible methods. |

We even had to correct our own account of the last row. An early review described the individual wallets as a departure from V4. Rereading the original showed they had been allowed all along. What we hadn't built was the extra ledger with genuinely shared capital. We kept the correction in the record.

## A practical disagreement about money

The easiest dashboard to build would have ranked all nine researchers by euros earned. Consider what that would have done to Brisa.

Brisa had a forecasting job. If it correctly expected a large move, it could still be entirely wrong about the direction. To turn that forecast into money, someone would have to invent an additional decision and assign the financial result to Brisa. The dashboard would be judging two different jobs as one.

We went back to the original questions. Norte's hourly method had to survive costs. Delta had to forecast better than repeating the latest observation. Brisa had to improve on a simple forecast of the size of fluctuations. Each comparison needed a different ruler.

| Question at the review | Decision at that point |
|---|---|
| Did Norte's hourly hypothesis survive the comparison? | Rejected. Changing the time interval would create a different experiment. |
| Did the first direction forecast from Delta help? | Rejected. The simple alternative had lower error. |
| Should we open Brisa's final test after a promising development result? | Keep it sealed while the method is reviewed. |
| Did the interest-rate team find a reliable improvement? | Curva's hypothesis was rejected. Eco's result was inconclusive. |

An inconclusive result and a rejection call for different next steps. In one case we might need more independent evidence. In the other we need a reason to expect a different outcome before trying a new version.

## From a schedule to a school

In the first rewrite we proposed a school. Give an investigator a task, close its forecast, move forward in time, reveal the outcome, then ask what should change. Running through time in order was more important than getting through many examples quickly.

An exercise with three pilot investigators exposed another shortcut. Brisa, Delta and Lince completed 20 cycles each. Each encountered a deliberately imposed rejection. After a restart, each recognised the repeated proposal and stopped it. That left 57 proposal tests out of 60 cycles.

This gave us good evidence that the records survived. The simulator had supplied the rejection and written the lessons at predetermined points. Claiming the agents had independently discovered those lessons would have given them credit for the work of the test harness.

## An example of a misleading counter

Imagine two batches from a reading experiment. A colleague returns the same cases in a different order with one extra case. Counting files gives two batches. Counting rows gives six observations. Neither number answers how many new cases arrived.

```python
first = ["oak", "elm", "ash"]
second = ["ash", "oak", "birch"]
seen = set(first)
new_cases = set(second) - seen

assert len(first) + len(second) == 6
assert len(seen | set(second)) == 4
assert new_cases == {"birch"}
```

This example detects exact overlap. Two different dates can still describe the same underlying event. Establishing independence takes more than checking identifiers.

## The agreement that became V4.1

Codex drafted a comparison with the original plan. Claude challenged the order and argued that a language model should earn its place by finding useful ideas. We added two conditions. A record showing that a lesson was read cannot establish that it caused an improvement. And a result averaged across a group cannot qualify one particular researcher.

The final plan organised 38 steps into eight phases. We stopped looking for one percentage that could represent the whole company. Three questions now sit next to each other.

| Question | Strongest evidence at this point | What would move us forward? |
|---|---|---|
| Can the company keep running? | A day of engine signals. | Recover from interruption with the correct state and outstanding work. |
| Does experience help? | Correctly selected examples can improve decisions in artificial worlds. | Let the researcher choose when the examples apply, and test that choice against a simpler alternative. |
| Is there an economic advantage? | Some hypotheses have already failed. | Independent results on unseen data, including costs, realistic execution and a fair comparison. |

The most useful change in V4.1 was permission to make progress on one question while another remained unanswered. We can repair a queue while a forecast matures. We cannot make that forecast mature sooner by running the queue faster.

[← Why the office grew an extra floor](04-office.md) · [Journal index](README.md) · [Next → What should a model have to prove?](06-models.md)
