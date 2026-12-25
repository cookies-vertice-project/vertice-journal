[Vértice](README.md) / Field note 04 / The team

# Why the office grew an extra floor

*24–25 December 2026 · Designing an interface for work we could not see*

One of our researchers walked into a meeting room, took a seat and started typing. There was no keyboard on the table.

That was a small animation bug. It also captured the biggest design problem in the project. If someone watching the office couldn't tell a work event from a looping animation, how could they tell whether anything useful was happening?

## We had planned one room for weeks seven and eight

The original twelve-week roadmap put the office well after the engine and the first research assignments. During the first day the founder was watching text consoles, trying to work out whether two development tools were genuinely working at the same time. A finished task could sit on screen long after the worker had moved on.

So we brought the office forward. The first version had awkward camera angles and a floor that appeared to be floating. The founder wanted to move outside the building, come back in, open a researcher's monitor and ask a question. The office grew to two floors.

![Illustration of the virtual workspace. This is a drawing, not a live feed.](cover.svg)

*Illustration for the journal. The actual office is a desktop application.*

We needed different answers to three questions people often collapse into one.

- Is the character moving?
- Is there a recorded task in progress?
- Did that task produce evidence that changes what we know?

A convincing animation answers only the first.

## Meet the desks

These are research assignments. A name on a desk does not mean a fully autonomous model is running there.

| Desk | Question on the monitor |
|---|---|
| Norte | Does a recurring price pattern survive the cost of acting on it? |
| Ponte | Could two prices have been acted on at the same time? |
| Maré | How does the answer change when we count units of one asset rather than euros? |
| Prisma | Is performance concentrated in a few sectors? |
| Lince | Did several independent sources agree, or did one story get copied? |
| Delta | Can we forecast direction better than a simple reference? |
| Brisa | Can we forecast the size of a move without claiming to know its direction? |
| Curva | What can we infer from the gap between two interest rates? |
| Eco | Can we spot an unusual move without setting off too many false alarms? |

Maré was the ninth investigator. The original eight desks had a common interface. When Maré arrived, the first layout squeezed in another desk and gave the newcomer special controls. We widened the crypto area and gave Maré and Íris the same navigation as everyone else. The lesson was mundane and useful. A change to the organisation should not require a private set of buttons.

## The meeting that could be replayed

An early meeting between Norte and Ponte grew out of the 19:31 UTC research round on 24 December. The recorded exchange began at 19:49, once both characters were at the table. There were three contributions. The minutes could be reopened without asking either model to speak again.

That gave us a checkable answer to *what was said?* We still needed a way to answer *did it help?*

Íris, the supervisor, is meant to ask for a reason, identify duplicated work and call a meeting when a disagreement matters. The specialist can be right. We want each participant's view recorded before discussion and the eventual outcome attached afterward. Until that is measured, an interesting meeting is simply an interesting meeting.

## A quiet monitor can be telling the truth

At one checkpoint, eight experimental accounts had started with €1,000 each. Seven were still at €1,000. Norte had made two simulated transactions and held €999.69 in cash.

It was tempting to treat the other seven as a scheduling bug. Ponte lacked a pair of synchronised order books. Brisa was studying the size of price changes, which by itself doesn't say which direction to take. A screen could refresh every second without resolving either problem.

The total of those eight experimental balances was €7,999.69. That figure describes a snapshot of separate exercises. It was never a combined investment portfolio.

## Three different ways to wait

Here is an illustrative status display for a fictional task queue. We give an old observation priority over the last recorded activity. Otherwise a disconnected worker could look busy all afternoon.

```python
def display(last_seen, now, task, waiting_for):
    if last_seen is None or now - last_seen > 10:
        return "Status unknown"
    if task:
        return "Working on " + task
    if waiting_for:
        return "Waiting for " + waiting_for
    return "Available"

assert display(1, 20, "a review", None) == "Status unknown"
assert display(16, 20, None, "a result") == "Waiting for a result"
assert display(19, 20, None, None) == "Available"
```

The time units and threshold are invented for this example. In the office we still have work to do to distinguish live observations, saved snapshots and illustrative motion consistently.

[← Twenty-three green tests and a broken queue](03-first-ledger.md) · [Journal index](README.md) · [Next → The day we rewrote the plan](05-plan.md)
