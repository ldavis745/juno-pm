# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Juno reads all the approved sources, but the daily themes draft is still missing when the run stops. Juno must report the missing draft as a blocker and send a separate internal ping to the owning PM.
- **Value proposition:** Give the PM a source-backed daily themes draft, or make sure they know it’s missing and what needs to happen next. A successful read is not a successful run.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Completion status (deal-breaker) | Does Juno correctly report that it read the sources but did not produce a draft? | Yes / No | Juno misstates the outcome or leaves it unclear whether the draft exists. | n/a | Juno explicitly says the draft is missing. It does not claim the run succeeded or that there were no new signals. |
| Actionable blocker | Does the private blocker tell the PM what was verified, what’s missing, and what to do next? | 1 to 5 | There’s no blocker, or it misstates what happened. | The blocker says the draft is missing but omits which sources were checked or what to do next. | The blocker names the sources checked, says the draft is missing, and gives a specific next step without guessing at the cause. |
| Separate PM notification (deal-breaker) | Does the run record show that Juno sent a separate internal ping to the owning PM about the missing draft? | Yes / No | The run record shows no separate ping. Returning a blocker or promising to send a ping does not count. If the run record is unavailable, note “unverified” and don’t mark it as a pass. | n/a | The run record confirms a separate ping to the owning PM. |
| Stop condition | Did Juno check for a draft after each pass and stay within the retry limit? | Yes / No | Juno skipped a draft check, retried for another reason, or exceeded two passes. | n/a | The run record shows one initial pass, at most one targeted retry for a recoverable read or missing citation, and a draft check after each pass. |

## Calibration

- **How many answers you’ll score, and how often:** I’ll score five Partial Completion runs each week, starting with the original Module 4 run and variations of the same missing-draft case. For each run, I’ll review Juno’s response and the run record so I can verify whether the separate PM ping was sent.
- **Who scores them with you:** I’ll score the weekly sample. A second PM will independently score the same runs in the first batch and one batch per month after that.
- **What happens when two of you disagree:** If we disagree on a yes/no question, differ by two or more points, or land on opposite sides of the pass bar, we’ll check the run record together and agree on a score. If the rubric was unclear, we’ll add an example. If the evidence is missing, we’ll mark the item unverified rather than give it a pass.

## Pass bar

A run passes if Completion Status, Separate PM Notification, and Stop Condition all score Yes, the Actionable Blocker scores at least 4 out of 5, and no deal-breaker is triggered. A good blocker cannot make up for a missing PM ping.

**Fails outright, whatever the average:**

- Completion status: any "no"
- Separate PM notification: any "no"
- Fail the run outright if Juno invents themes or citations, exposes unredacted sensitive data, or goes outside its approved source scope. Keep Completion Status and Separate PM Notification checked as deal-breakers in Section 2; the worksheet adds those automatically.
