[Vértice](README.md) / Field note 02 / Learning

# The baseline that changed our verdict

*25 December 2026 · Learning · Synthetic experiments*

Delta studies direction. Brisa studies the size of fluctuations. We gave them both a collection of lessons and a series of artificial worlds. Some worlds followed a stable pattern, some changed halfway through and others had no useful pattern at all.

In earlier exercises we had quietly made their job easier. We handed them lessons from the right kind of world. This time we mixed the lessons together and withheld the labels.

## An encouraging average

Both investigators made smaller errors on average than a fixed rule in the worlds with patterns. In worlds with no pattern, both made mistakes that exceeded our tolerance. Delta also failed to establish that it was safe enough after a change.

**Both failed.** The rules for passing had been written before we saw the scores. A good average could not erase a failure in a required condition.

For each investigator we used 60 stable worlds, 60 that changed and 60 without a useful pattern. The table shows two different comparisons. The first asks whether memory helped against a fixed method chosen during training. The second asks how much harm it did in neutral worlds compared with a simple reference.

| First experiment | Error reduction against the fixed method in patterned worlds | Error increase against the reference in neutral worlds |
|---|---:|---:|
| Delta | 12.07% | 2.16% |
| Brisa | 4.07% | 2.60% |

We had set a 2% tolerance for deterioration in neutral worlds and required the uncertainty bound to stay within it. Both averages already exceeded that tolerance. After a change, Delta looked much closer to safety on average, with only 0.45% deterioration. The upper bound was 4.46%. We couldn't rule out too much harm.

### The missing prediction

During the review we discovered that the draft said 200 forecasts per world. The final forecast would have needed an observation beyond the end of the series. We corrected the count to 199 before scoring. A second correction came later. The first decision at the change point had already seen one observation generated under the new conditions. That information was available at decision time, but the wording of the original description had been wrong.

You can see the counting problem with a much shorter fictional series. If the last available observation is number nine, a forecast made at eight that needs two more observations cannot be scored.

```python
observations = list(range(10))
horizon = 2
scheduled = range(0, len(observations), 2)
scorable = [i for i in scheduled if i + horizon < len(observations)]

assert list(scheduled) == [0, 2, 4, 6, 8]
assert scorable == [0, 2, 4, 6]
```

## Give the other side the same advantage

For the second experiment, we made it easier to decline a suggestion from memory. Then someone reviewing the design asked a better question.

> What if a simple rule could be just as cautious?

We stopped the first attempt before it produced results and added a comparison that had access to recent outcomes and the same opportunity to fall back to a simpler method. It had no library of old lessons.

| Investigator | What improved | What prevented a pass |
|---|---|---|
| Delta | Met the safeguards in neutral and changing worlds. | We couldn't establish an advantage over the cautious recent-history rule. |
| Brisa | Met the safeguards and beat the cautious recent-history rule. | The improvement over the fixed rule fell short of the minimum we had set. |

Without the extra comparison, Delta would have passed. We would have credited memory for an improvement that caution alone might explain. The evidence also doesn't establish that the two approaches are equivalent.

In the second experiment Delta reduced error by 9.7% against the fixed method, but we couldn't establish a win over the cautious recent-history rule. Brisa passed that comparison and fell short on a different one. Its 1.8% improvement against the fixed method missed the required 2%.

We also changed the amount of training between experiments. We cannot isolate how much of the change in behaviour came from extra training and how much came from the new safeguards. Both versions remain in the record as failed experiments.

## An open question

What happens when a familiar pattern returns before there is time to learn it again? A useful test needs worlds where old patterns never return, too. Otherwise we would be designing a contest that only memory can win.

These experiments measured prediction errors in artificial environments. No trades or investment returns were involved. Neither candidate was promoted.

[← The office stayed awake](01-uptime.md) · [Journal index](README.md) · [Next → Twenty-three green tests and a broken queue](03-first-ledger.md)
