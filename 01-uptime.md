[Vértice](README.md) / Field note 01

# The office stayed awake

*24–25 December 2026 · Engineering · Simulation*

The first question we asked of our virtual office was deliberately boring. If we closed the dashboard and walked away, would the engine keep leaving evidence that it was alive?

We recorded a signal once a minute for a day. There were **1,441 signals**. The first marked the start and the last marked the end, with 1,440 one-minute intervals between them. The longest gap was just under 61 seconds.

That answered one question. It left another open.

## A day of uptime has more than one meaning

Our test started while the workstation was unlocked. We also wanted to know whether the engine could spend a full day running with the session locked and the display off.

| Observation | Result |
|---|---:|
| Expected signals | 1,441 |
| Recorded signals | 1,441 |
| Samples with both the session locked and the display off | 602 |

The two conditions coincided in only part of the record. Even then, a sample tells us what was observable at that instant. We can't fill in the time between observations by assumption.

We kept the run as evidence of engine continuity and left the unattended-operation requirement open. A restart, a missing data source and the loss of a storage device each require their own test.

## What changes in the next test

Start the clock only when the required conditions are present. Report missing observations separately. Verify that a paused system stays paused after recovery.

The more interesting question came next. A process can keep running for a day while repeating the same mistake every minute. How would we know if it learned anything?

[Next · The baseline that changed our verdict →](02-memory.md)
