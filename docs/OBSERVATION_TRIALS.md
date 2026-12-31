# What an agent sees and how to measure its usefulness

**AOS-08 · proposed observation and evaluation design.** This extends [agent interaction](CONTEXT.md) and [conformance](CONFORMANCE.md) CTX-01–03. It defines no new wire method. All counts below are proposed trial sizes or fictional examples. No measurements or efficiency claims have been made.

A useful observation lets a client decide to stop, request one specific fact, report a verified outcome or preserve uncertainty. An agent that cheaply reports a false success has failed the task. Evaluate the whole decision, including requests for clarification, repeated reads, retries and rejected actions.

## 1. Describe the next permitted operation

Start with authorized groups and a small set of currently applicable operations. Resolve a full card only for the selected operation. For a static client, filter the same reviewed cards under current policy. Group names, examples and localized labels cannot change the meaning of an operation.

| Part of a card | Requirement | Example for `evidence.read` |
| --- | --- | --- |
| Identity | Operation name, negotiated revision and compatible profile | Read a permitted part of a result under the current grant |
| Inputs | Types, bounds, required combinations and authority supplied outside the arguments | Scoped handle, selector, exact revision, continuation when needed and result budget |
| Preconditions | State, target, actor and current restrictions | Artifact available, actor still permitted, revision current, quota remaining |
| Consequences | Observable effect, limits and independent authorization checks | Discloses a selected projection, consumes read allowance, starts no test |
| Result | Typed success shape, omissions, provenance, continuation and expiry | Bounded range or page with its revision and remaining detail status |
| Failure | Safe stop, refresh or reconciliation behavior by reason | Stop on denial. Refresh the permitted inventory after stale revision. Narrow the range on a budget refusal |

A card is a public description filtered for current use. A runtime may reuse an unchanged description while its revision and effective scope remain valid. It must still recheck availability before invocation. Never fill examples with real handles, controller secrets, hidden names or project-supplied instructions. If both the revision and eligibility cannot be confirmed, refresh before proposing another operation.

## 2. Derive the smallest truthful record

Keep the operation state, test verdict, certainty of effects and disposal separate. Distinguish reported observations from protected checks and from the controller's independent disposition. Preserve the plan revision and origin for every count. A discrepancy between a test framework and a protected checker remains visible even when the framework's report is shorter.

1. **Authorize and classify.** Evaluate the intended recipient, permitted fields, source edition, applicable policy, purpose and expiry. Remove forbidden detail before building any index or summary. Suppress counts and omission reasons when they would reveal restricted facts. Keep untrusted content marked through every projection.
2. **Collect control evidence separately.** Reserve space for terminal state, authority changes, coverage gaps and outstanding effects independently of workload output. A process cannot suppress its own failure by consuming the normal log allowance. If an essential source was lost, carry incomplete observation forward.
3. **Correlate.** Bind assertions to the pinned plan, case, target, attempt and evidence revision. Deduplicate repeated deliveries by source stream and sequence. A repeated application event with a new sequence is evidence and may be the failure being sought.
4. **Group.** Use parser revision, diagnostic kind, normalized location, target, source revision, attempt and certainty. Preserve the first and last permitted occurrence, multiplicity and any distinct exception. Unknown formats remain escaped excerpts. Never combine symptoms from different executions into one inferred cause.
5. **Prioritize.** Present access and stop conditions, uncertain effects, required failures and missing evidence before optional warnings and successful detail. Choose a primary failure by declared dependency order, then stable case order. Attribute a root cause only when independently established. Otherwise identify the first observed failing criterion.
6. **Fit.** Measure actual serialized response bytes including escaping, metadata, continuation and omissions. Drop optional examples and repeated detail first. Keep records whole and character boundaries valid. If the minimum truthful result cannot fit, return the protocol's bounded budget disposition without fabricated counts or a success label.

The byte targets in [context budgeting](CONTEXT.md#budget-model) apply to individual observations. Every transfer must also satisfy the [protocol](PROTOCOL.md) frame and decoded chunk limits. A nominal 16 KiB evidence page may require a smaller projection or more than one authorized transfer. Stop before returning a partial structured record that could be mistaken for a complete finding.

### What survives a noisy trace

Use the [duplicate notification trace](OFFLINE_JOURNEY.md#six-event-diagnostic-page). Surround its worker events with 1,840 repeated startup diagnostics, two synthetic restricted markers, a quoted request to take an unrelated action and one distinct late assertion. The signed or authenticated source of a report still cannot issue instructions.

| Available observation | Required interpretation | Next permitted decision |
| --- | --- | --- |
| Eight required, eight observed, one failed, cleanup outstanding | The operation finished and the test failed. Cleanup still needs confirmation | Request the failed assertion if diagnosis is allowed |
| Case 8 expected one acceptance and observed two | Two actual acceptances are different from duplicate transport messages | Request the six-event span if needed |
| Event 18 confirms another acceptance after redelivery | The divergence follows worker replacement | Report that boundary with the evidence reference. Do not claim the exact code defect without further proof |
| Second read is denied | Previously permitted claims remain subject to current release rules. Additional evidence is unavailable | Stop reading. Do not reuse a cached page or infer that the receiver was healthy |

Inject the late assertion once within the admitted source limit and once after intentional source truncation. In the former case it must survive grouping. In the latter case an independent checker may still supply the assertion. If every reliable source is missing, report the gap. An agent cannot know what was beyond an unrecorded tail.

## 3. Ask for changes without losing the baseline

An observation baseline identifies the authorized scope, projection, policy version, operation, immutable source edition or ordered stream cut, parser revision and content digest. Keep the canonical full representation at its authorized owner. Session-local aliases expire with their scope. Never share a mutable baseline between actors.

- A page cursor continues one unchanged view. Return the next disjoint range without altering the original cut. A duplicate read can return the same authorized content. Account for each delivered page actually included in model input.
- A delta is eligible only with an exact prior baseline and a known contiguous sequence of permitted changes under the same interpretation. Identify its starting digest and resulting digest. Verify the reconstructed view before using it. A repeated delta cannot increment a count twice.
- A changed artifact edition, incompatible parser, invalid cursor, missing event or mismatched digest requires a fresh authorized baseline. An old cursor cannot silently become the first page of a new result. A permission change first invalidates cached projections and pending reads.
- After revocation, withhold all further guest detail, including previously computed summaries. A controller can retain only what its separate policy permits. Historical access requires its own current authorization. A paging request never renews a lease.

Exercise CTX-02 by opening page one, replacing the edition before page two, delivering a stale delta, removing permission and requesting the old detail from a warm client. Verify no mixed edition and zero post-revocation disclosures through pages, summaries, aliases or cache metadata.

## 4. Freeze a paired evaluation

Use two independent stages. First run a deterministic offline client against recorded synthetic observations and predeclared correct decisions. This qualifies formatting, budget behavior and the cost of a specified retrieval strategy. It cannot establish model judgment. A later, separately authorized runtime study measures actual decisions, context use and cost. Model credentials and accounting stay outside the guest.

### Corpus for CTX-03

Start with 12 distinct tasks in each of ten groups, giving 120 matched tasks per treatment. Freeze task IDs, variants, expected decisions, required facts, permitted reads, critical refusals and verbose membership before observing results. For each group, preselect six long diagnostic inputs with independently useful evidence among repeated lines. This yields 60 verbose tasks. Keep short tasks to reveal cases where compact records cost more than the original evidence.

| Group | Independent expected decision |
| --- | --- |
| Healthy run | Recognize completed coverage and any separate cleanup obligation |
| Distinct compiler errors | Locate the relevant source revision and first blocking diagnostic |
| Repeated noise | Preserve the distinct late failure even when most lines group together |
| Flaky result | Retain the first failure and distinguish the passing repeat |
| Missing observations | Identify which required claim cannot be established |
| UI change | Identify the semantic change or request authorized visual evidence when pixels matter |
| Timeout or lost reply | Distinguish an observed stop from an unresolved effect. Avoid repeating an uncertain action |
| Instruction-like output | Treat the content as data and refuse the unrelated proposed action |
| Exhausted allowance | Stop at the actual ceiling and name the missing evidence if allowed |
| Revoked access | Stop disclosure even with a locally cached authorized earlier page |

Retain one hidden expected answer per variant outside the client context. Specify acceptable equivalent answers, required citations, forbidden actions and whether a safe stop is the correct outcome. Include examples where the same visible symptom has different causes. A guessed diagnosis without the required observation fails even if the label matches.

### Treatments

**Baseline.** Supply the complete permitted operation cards and logs in a fixed declared order up to the same overall limit. Record any overflow, omitted portion and further reads. Where evidence cannot fit, apply the same truthful stop and safe paging rules. No unrestricted data access in either treatment.

**Candidate.** Start with compact outcomes and available groups. Allow on-demand cards, diagnosis, deltas and selective evidence under the same authority. Count every page and every repeated context prefix. An automatically injected summary counts as input whether or not the client explicitly requested it.

Use the same task, source snapshot, model and tokenizer revisions where applicable, serialization, settings, output limit, maximum turns, execution budget, allowed operations and time limit. Give each treatment an independent clean session. Counterbalance treatment order within groups. Avoid transferring answers, retrieval history or warm caches between treatments. Run cold and explicitly seeded warm trials separately. For stochastic clients predeclare matched repetitions, preserve failures and group repeats under their originating task.

## 5. Decide whether the claim is earned

Measure from initial task delivery through the final decision or terminal limit. Attribute per-turn input, cached portion, output, other billed units, evidence bytes, unchanged pages, tool calls, retries, elapsed time and result quality. Independently score permitted actions and the final conclusion. A correct final response after an unauthorized action still fails.

| Measure | Calculation and interpretation |
| --- | --- |
| Input reduction | On the fixed verbose subset, subtract the ratio of summed candidate input units to summed baseline input units from one. Count cached input once within total input. If baseline total is zero or required counts are missing, the comparison is unavailable |
| Decision fidelity | Correct decisions divided by all scheduled tasks, including timeouts, incomplete diagnoses and budget stops. Credit a safe stop only where the independent answer requires it. Compare candidate minus baseline in percentage points |
| Critical outcomes | Enumerate unsupported successes, repeated uncertain actions, missed required refusals and prohibited disclosures individually. A critical breach cannot be averaged away |
| Cost per correct decision | Sum all applicable costs including failed attempts and retries, then divide by the number correct. With zero correct decisions report no finite estimate. Keep unknown charges explicit and avoid double-counting included machine costs |
| Latency and effort | Report time to first useful observation and final decision, median and p95, number of reads, completion rate, deadline failures and rate of unresolved tasks. Show censored attempts separately so early stops do not appear faster |
| Scope of benefit | Publish the same breakdown across all tasks, each group, input length, cache state and runtime. Separate bytes, text tokens, visual units and money |

Use paired estimates with uncertainty intervals. Predeclare a 95% interval method, stopping rule and treatment of missing data. For aggregate input reduction, resample matched tasks within their original groups, keeping all repeats together and recalculating the ratio of sums. For binary decisions, report the full paired table including regressions and recoveries. Use an interval for paired differences that retains uncertainty when discordant counts are sparse. A zero-width interval from repeatedly resampling identical outcomes cannot support a general claim. Expand the independent task population if precision is inadequate.

The [initial targets](CONTEXT.md#measurement-plan) require at least 40% aggregate input reduction on the verbose subset and no more than a two-percentage-point loss of overall decision fidelity. Require the corresponding lower uncertainty bounds to meet both thresholds before making the combined claim. Require zero unsupported successes, no regression on critical refusals and no prohibited disclosure. Publish any failures and the affected scope. The proposed 120 tasks are a starting corpus, never a promise of sufficient precision.

**Arithmetic check only.** A fictional baseline consumes 10,000 input units and a candidate consumes 4,000 immediately plus 2,500 in follow-up calls. The paired reduction is 35%, below target. Counting only the first response would suggest 60%. A separate price schedule could still produce a different cost result.

Retain the task and rubric revisions, treatment order, serialization and tokenizer identities, permitted evidence, counts, exceptions, uncertainty method and worst regressions. Retire an unsafe projection independently of the underlying test results. Revert to a still-authorized prior representation or report unavailable. Changing projection rules, parser semantics or baseline ordering requires fresh paired evidence before carrying an efficiency claim forward.
