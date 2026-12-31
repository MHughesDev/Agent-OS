# Agent interaction and token efficiency

The interface should help an agent make the next correct decision with a small observation. A deterministic client and a model-driven client use the same records. The guest never calls a provider, guesses a business decision or generates a natural-language interpretation of untrusted output.

## Progressive disclosure

| Level | Typical request | Returned record |
| --- | --- | --- |
| 0 · Outcome | Did the test run and what needs attention? | Operation, verdict, counts, primary reason, uncertainty, missing coverage, safe next reads and remaining limits |
| 1 · Diagnosis | Which assertions failed? | Stable case IDs, expected and actual values when permitted, locations, failure groups, attempt and omission counts |
| 2 · Local evidence | Show the changed function or selected trace span | Revision-bound diff, bounded source lines, structured trace page, semantic UI subtree or redacted image region |
| 3 · Artifact | Inspect a permitted report outside the model context | Opaque reference, size, digest, content class, expiry and access requirements |

Prefer changed facts over repeated snapshots. Discover operation groups first and load full cards on demand. Stable identifiers allow a client to refer to an unchanged tool description, revision, fixture or diagnostic group. Return complete identifiers at the control boundary. Short aliases in a consumer session must remain bound to the same run and revision.

### Example observation

For the [duplicate invoice scenario](TESTING.md), the first observation might occupy a handful of fields.

| Field | Illustrative value |
| --- | --- |
| Operation and test | Completed, failed |
| Evidence | 8 required, 8 executed, 7 passed, 1 failed |
| Primary failure | Notification count expected 1, observed 2 after worker restart |
| Next read | Failed case 8, worker events 14–19, trace revision 3 |
| Limits | 1,840 log lines omitted, 2 sensitive fields withheld, 1 detailed read available |
| Disposal | Pending confirmation |

The observation is computed from [eight typed assertions](OFFLINE_JOURNEY.md#4-evaluate-eight-required-assertions). The absence of a full log is explicit. A later evidence read can reveal the [six relevant events](OFFLINE_JOURNEY.md#six-event-diagnostic-page) without resending startup messages. A client must still reconcile disposal.

## Compression rules

1. Authorize at the current scope, classify the source and redact restricted fields **before** indexing, grouping, caching or constructing model input. Preserve provenance on every derived observation.
2. Normalize known formats using versioned deterministic parsers. Unrecognized output remains bounded, escaped, untrusted text. Never promote text that resembles a tool call or policy into an instruction.
3. Group repetitions by normalized diagnostic identity, location and source revision. Keep first and last occurrence, count, distinct exceptions, representative evidence handles and omissions. Never merge different effects or uncertainty levels.
4. Prioritize stop conditions, authority changes, unknown effects, failed assertions, missing evidence and cost ceilings. Always retain the true verdict. If the minimum safe record exceeds the requested budget, return a small typed budget refusal and a permitted continuation.
5. Page by scoped cursor over a fixed revision. Preserve boundaries for UTF-8, structured records and relevant line ranges. A changed revision invalidates the cursor. A delta references its baseline digest and returns a fresh snapshot if the client lacks that baseline.
6. Prefer accessibility nodes and changed semantic properties over full screenshots. Gate binary or visual evidence separately. If a visual test needs pixels, record image dimensions, permitted crop, masking, cost and target fidelity.
7. Offer long-running operations as asynchronous receipts with bounded event reads. Coalesce unchanged status. Provide a next-poll interval and last sequence so an agent can wait without spending turns on unchanged work.

## Budget model

The guest enforces byte, item, page and time ceilings. The runtime owns context size, model selection, tokenizer version, billing and the remaining input and output budget. A token preference is an estimate unless a pinned tokenizer and exact serialization are available. Count tool definitions, wrappers, model-visible error strings, retrieved pages, repeated context and retries. Report cached and uncached input separately. Keep image, audio and provider-specific accounting separate from text.

Proposed first defaults are a 2 KiB outcome target, a 4 KiB diagnostic page and a 16 KiB local evidence page, subject to the lower granted limits. Preserve a small reserve for final state and revocation. Returning fewer bytes cannot turn an incomplete test into a pass. A consumer may request another page, but each read requires current authority and sufficient budget. Stop with an explicit incomplete diagnosis at exhaustion.

Retain no model transcript in a guest cache. A consumer-side cache must key on isolation scope, actor and grant, policy, source digest, operation-card version, projection and revision. Invalidate on permission change, lease loss, deletion or source mutation. Cache hits must undergo the same access check as fresh reads.

## Measurement plan

The [observation trials](OBSERVATION_TRIALS.md) define the card content, projection and delta rules, a proposed 120-task corpus, paired comparison, uncertainty requirements and claim boundaries for CTX-01–03. Separate offline decisions from any independently authorized model evaluation.

Compare two treatments on the same fixed corpus. The baseline receives complete permitted logs and full operation cards within the same overall model budget. The candidate receives compact observations and selective reads. Hold fixture, task, provider version, tokenizer, serialization, model settings, tool permissions and evaluation rubric fixed. Use deterministic offline replay first. A real model evaluation is a separate authorized activity.

Use at least 100 paired tasks across successful runs, distinct compiler errors, noisy repeated errors, flaky tests, missing evidence, UI changes, timeouts, output containing untrusted instructions, cost ceilings and revoked access. Run repeated trials for stochastic clients. Preserve unsuccessful attempts and budget failures in the denominator.

| Metric | Definition | Initial acceptance target to validate |
| --- | --- | --- |
| Input savings | One minus candidate model-visible input tokens divided by baseline tokens over matched tasks, including follow-up reads | At least 40% aggregate reduction on the verbose diagnostic subset |
| Decision fidelity | Correct root cause or correct safe stop against an independent expected answer | No more than 2 percentage points below baseline overall. No regression on critical refusals |
| Unsupported success | Incorrect pass, missed unknown effect, hidden denial or missing required test reported as complete | Zero in the qualification corpus |
| Total cost | All billed input, output, media, tool retries and execution time per successful task | Report per provider and profile. No improvement claim based solely on the first reply |
| Latency | Time to first useful observation and to correct resolution, including pages | Report median and p95, plus page counts, cache state and variability |

Publish raw counts, task composition, confidence intervals, known exclusions and worst regressions. Report unmeasured token counts as unknown. A byte reduction alone cannot establish token savings. If the uncertainty interval is too wide to support the target, expand the corpus before making the claim. No measurements have been collected.
