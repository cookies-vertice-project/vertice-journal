[Vértice](README.md) / Field note 03 / Origins

# Twenty-three green tests and a broken queue

*24 December 2026 · A retrospective on our first hour*

The first €8 we ever earned existed entirely inside an accounting exercise. A fictional account started with €10,000, bought two units at €100 each and sold both at €105. Each order cost €1. The final balance was €10,008.

Then the same sale arrived a second time.

That last detail was the point of the exercise. Imagine a program that records a sale, crashes before it can confirm receipt, then wakes up to find the original request waiting. Processing it twice would create a second transaction out of a communication failure.

Our little simulator got the answer right. All 23 tests passed.

## Six minutes later

At 15:08 UTC we recorded the first version in Git. By 15:14 we had logged an independent reading by Claude Code and a set of reproductions by Codex using temporary databases. One change to the story was enough to break the queue.

Send a purchase twice with the same identifier, but change the price the second time. Now the two messages disagree about what happened. The engine caught the conflict. On its next attempt it encountered the same conflict. The legitimate sale waiting behind it never got a turn.

Two more cases exposed different problems.

| What we tried | What went wrong | What changed |
|---|---|---|
| Give a tiny fictional purchase an absurdly large fee. | The engine noticed the loss only after accepting the purchase. | Include the fee in the decision before accepting the event. |
| Submit a purchase at an absurd price with too little cash. | The engine refused the request but remembered the proposed price as a new high. The next ordinary price looked like a crash. | Keep an unaccepted proposal separate from a trustworthy observation. |
| Retry a request with conflicting details. | One disputed event blocked unrelated work. | Isolate the conflict, check the ledger and resume only the work that is safe to resume. |

The most unsettling bug was the second one. A rejected request could still change a later decision.

## A small example you can run

Here is a toy inbox for a library. It makes the distinction we missed between a new request, an ordinary retry and a contradiction. This is a teaching example written for the journal. It has no connection to the private engine.

```python
def receive(inbox, request_id, book):
    if request_id not in inbox:
        inbox[request_id] = book
        return "accepted"
    if inbox[request_id] == book:
        return "already recorded"
    return "conflict"

inbox = {}
assert receive(inbox, 1, "Atlas") == "accepted"
assert receive(inbox, 1, "Atlas") == "already recorded"
assert receive(inbox, 1, "Orbits") == "conflict"
assert receive(inbox, 2, "Tides") == "accepted"
assert inbox == {1: "Atlas", 2: "Tides"}
```

This dictionary disappears when Python exits. A real queue has to preserve the identifier and its effect together across a crash. That is a separate test.

## The second version made us wait

By 15:20 the next version had isolated conflicts and moved the cost checks earlier. Its 37 tests passed. We had also made a routine batch of checks increasingly expensive by revisiting the ledger again and again.

We changed when the program rechecked the entire record. It still performed a full check at the boundaries of a batch and when it detected unexpected writes. Inside a normal batch it checked the changes as it went.

| Evaluations in one batch | Earlier version | Revised version |
|---:|---:|---:|
| 100 | 129 ms | 9 ms |
| 200 | 470 ms | 16 ms |
| 400 | 1,917 ms | 33 ms |

These were medians of three timed runs after warm-up, in memory, on the same artificial inputs. The largest batch was about 58 times faster. The benchmark excluded disk latency, live data collection and model inference. It tells us nothing about the speed of a whole trading system.

At 15:31 the revised version had 48 passing tests. The fictional account still had €10,008. The number that looked most important at the start had not moved at all.

[← The baseline that changed our verdict](02-memory.md) · [Journal index](README.md) · [Next → Why the office grew an extra floor](04-office.md)
