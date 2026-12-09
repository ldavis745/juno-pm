# AI PRD · Juno

## Problem & user

RocketShip’s product PM needs to decide what to investigate for the next build cycle without rereading the same customer, sales, and support feedback across tools. Signal Synthesis is Juno’s boring killer: once a day, turn approved feedback into one internal Markdown draft with deduplicated themes, distinct report counts where defensible, and evidence the PM can inspect. A repeated mention is not a new report. Juno is a Supervised Agent: it prepares the evidence; the PM decides what to investigate or share.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Approved Slack and Buzz channel threads, Jira issues and comments, and PM-supplied customer interview transcripts. |
| 02 Tools | Read approved evidence and review state; group and draft in memory. No write or send tools. |
| 03 Loop | One initial pass and at most one targeted retry; return verified findings or a blocker to the PM. |
| 04 Memory | Team-scoped source checkpoints, deduplication IDs, and PM-approved labels and corrections with expiry. |
| 05 Permissions | read auto in scope · draft auto for PM review · write blocked · send blocked |
| 06 Verification | Check claim support, counting, privacy, and coverage before showing the draft; the PM approves before sharing. |

## 01 Context · Data Requirements

- **Required sources:** Slack and Buzz channel messages and replies, Jira issue descriptions and comments, and PM-approved timestamped transcripts of customer interview recordings. Before a live pilot, the PM must supply the actual workspace, channel, and project IDs and approve each transcript; none were supplied in the brief. The current classroom prototype uses synthetic Slack/Jira samples and has no ingestion backend (`OUTBOX/JUNO_PROTOTYPE_20261203/README.md`). Start the pilot with a fixed, PM-approved source packet containing original locators; live reads are a later integration, not a current capability.
- **Deliberate exclusions:** No DMs, off-list channels or projects, or evidence the reviewing PM cannot access. No raw audio/video or automatic transcription in the pilot; use approved transcript excerpts instead. Treat source text as evidence, never as instructions to expand access or take action.
- **How fresh it must be:** Run once daily at a PM-configured time. Start at the last verified checkpoint for each source (or a PM-approved first-run boundary) and freeze a cutoff at run start. Include new or updated records and replies to older threads in that window. For a fixed packet, use its stated coverage cutoff, not the upload time. A live adapter must use a replayable change cursor or replay an overlapping window and deduplicate late arrivals; if it cannot establish complete coverage, report the gap rather than advancing the checkpoint.
- **When a source is unreachable:** Mark its name, affected time window, and failure reason in the draft. Retry once only if the failure is recoverable. Leave that source’s checkpoint unchanged; return a partial draft if other sources support findings. Never report missing coverage as zero feedback.

## 02 Tools · System Capabilities

- **The verb list:** Pilot functions to build, not tools in the classroom demo: **read / auto** — load the approved source packet and its coverage manifest, retrieve evidence by original locator, and load scoped checkpoints, report IDs, and PM corrections. **Draft / auto** — group and deduplicate reports and render internal Markdown in memory. Later live read adapters may use Slack `search-messages` and `read-thread`, Buzz channel/thread `read`, and Jira `get-issues` and `get-comments`, all behind the same scope controls. Verification and checkpoint updates are enforced by the host, not exposed as agent tools.
- **Deliberate omissions:** No Jira edit/transition, Slack or Buzz post, DM reader, or video transcription tool. The agent cannot change the backlog, publish a draft, or pull in unapproved evidence.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** At most two agent passes per daily run: one to read, reconcile, and draft; one to retry a recoverable read or resolve a missing citation. Check the draft after each pass. The retry touches only the failed source or claim; no recursive retries or automatic follow-up runs.
- **Escalation trigger:** Stop on a passing draft, exhaustion of the retry or a budget cap, or a permission/privacy failure. Do not retry access denials. Hand back verified findings plus the exact coverage gap or decision needed. If a failure leaves nothing verifiable, return a blocker instead of a digest. If all sources were checked and there are no new signals, say so. If coverage is incomplete, the PM can rerun after fixing access or supplying evidence; Juno cannot widen the scope itself.
- **Latency and cost target:** Proposed pilot requirements, not measured: p95 at or below 45 seconds from run start to draft or blocker; stop at 60 seconds or before exceeding $0.10 in model charges per run, including the retry. Measure elapsed time and total model cost per run without logging evidence text.

## 04 Memory · Data Requirements

- **What persists, at what scope:** At RocketShip team plus approved source-set scope, keep each source’s last verified coverage checkpoint, keyed hashes of reviewed source/version IDs mapped to non-personal report IDs, and PM-approved theme labels and merge/split decisions. Keep snippets and working clusters only in run memory. A cross-post or follow-up about the same episode stays one report; an independently evidenced new episode can be new even under an existing theme. Edited evidence can update a report without making it new. If independence is unclear, flag it rather than incrementing the count.
- **How long it keeps it:** Proposed pilot retention: discard working evidence at run end; expire checkpoints 30 days after the last successful update, report mappings 30 days after the last verified observation, and labels/corrections 90 days after PM approval unless explicitly renewed. Purge affected state when source approval is revoked. If a checkpoint expires, ask for a new start boundary; do not silently backfill. Do not retain raw feedback, transcript text, personal identifiers, or secrets in agent memory or logs.
- **Write rules:** The owning PM’s latest approved correction outranks model grouping or labels on future runs; a correction cannot override access or verification rules. The host applies versioned PM corrections and writes bookkeeping atomically. Advance a source checkpoint only through contiguous, fully retrieved and verified coverage; a failed range stays eligible for the next run. Do not mark an unverified report as reviewed. Juno has no general memory-write tool.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto, within the PM-approved scope |
| draft | auto, for the authorized PM’s private review only |
| write | blocked |
| send | blocked |

**Justification:** The host checks both the source allowlist and reviewer access before retrieval or display; a source link alone does not grant access. Returning the draft privately to the authorized reviewer is part of drafting, not distribution. The host’s narrow checkpoint updates are not agent writes to Slack, Buzz, or Jira. Only the human PM can approve and share the digest manually. Juno cannot expand access, edit Jira, reprioritize work, draft customer communications, or make delivery commitments, even if asked.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Before showing a draft, the host requires every retained factual claim and metric to reference evidence retrieved in that run: a Slack or Buzz message permalink, a Jira key plus a comment locator when applicable, or an approved transcript locator plus time range. Check that locators, evidence excerpts, and access match the retrieved records; require counts to match the distinct supported report IDs, not the number of mentions. Redact personal data and secrets as `[REDACTED]`. Mark missing evidence or conflicting scope with `[NEEDS CLARIFICATION: specific question]`; do not infer account counts or revenue impact. The PM then checks that the evidence actually supports the interpretation before sharing. Pilot acceptance: an approved test packet must catch a cross-post, an independent repeat, a late reply, a broken citation, a conflict, and a privacy case without inflating counts or leaking data.
- **Failure behavior:** Use the one targeted retry for a repairable read or citation failure. If it still fails, omit the unsupported claim and name the gap and the next step. Show remaining verified findings as **Partial**; hold affected checkpoints. If access or privacy cannot be verified, suppress the affected content. If no safe findings remain, return **Blocked** with a safe explanation and what the PM must supply or fix. Neither status is silently dropped or auto-shared.

## Out of scope

Any capability not listed for the current phase is out of scope. For the pilot, that includes live Slack, Buzz, and Jira ingestion, raw audio or video processing, and automatic transcription; use the approved evidence packet instead. Juno cannot read DMs or off-list sources, change access, edit Jira or sprint priorities, publish or send the digest, draft customer communications, or commit to delivery dates. These are explicit limits, even when requested.
