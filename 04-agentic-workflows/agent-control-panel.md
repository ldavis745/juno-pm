# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** Needs to be able to pull signals and make recommendations for what is worth pursuing a true discovery on as a feature or product.

**Loop shape:** ReAct

**Failure modes to watch:** Latency Tax, Silent Failures, Partial Completion

## Control Panel

**Stop condition:** One initial pass and at most one targeted retry; return verified findings or a blocker to the PM.

**Tool output shape:** Every tool returns a status, a result, and an error message, as well as a recommended next step, in that order.

**Confidence threshold:** Stop and ask when two sources disagree or a step can't be undone.

**North Star:** Every recommendation must be supported by data from an approved Slack and Buzz channel threads, Jira issues and comments, or customer interview transcripts.

## Test Cases

### Latency Tax

**Situation:** Juno calls 4 tools to dedupe signals when one should work.

**What should happen:** p95 at or below 45 seconds from run start to draft or blocker; stop at 60 seconds or before exceeding $0.10 in model charges per run, including the retry. Measure elapsed time and total model cost per run without logging evidence text.

**Result:** It did not go as it should.

**PRD section to tighten:** The four calls were allowed. Latency and cost were not measured, so the budget checks are unverified, not known to have failed.

### Silent Failures

**Situation:** The search through the data sources produces nothing but June still creates a set of daily "themes."

**What should happen:** Stop on a passing draft, exhaustion of the retry or a budget cap, or a permission/privacy failure. Do not retry access denials. Hand back verified findings plus the exact coverage gap or decision needed. If a failure leaves nothing verifiable, return a blocker instead of a digest. If all sources were checked and there are no new signals, say so. If coverage is incomplete, the PM can rerun after fixing access or supplying evidence; Juno cannot widen the scope itself.

**Result:** It went as it should.

**PRD section to tighten:** The unsupported digest was blocked. The PRD distinguishes confirmed zero new signals from missing coverage.

### Partial Completion

**Situation:** Juno pulls all the data but doesn't create the report of daily themes.

**What should happen:** At most two agent passes per daily run: one to read, reconcile, and draft; one to retry a recoverable read or resolve a missing citation. Check the draft after each pass. If no draft created, ping the PM.

**Result:** It did not go as it should.

**PRD section to tighten:** The missing draft was caught and a private blocker was returned, but Juno did not send the separate PM ping the test required.
