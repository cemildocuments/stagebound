# Experiment definitions and result tables

## What changes

A profile is a fixed installed inventory. An observation proposes an upgrade from that inventory. A plan's identity is the ordered mapping from changed binary names to selected versions and the corresponding archive file digests. Installed names outside that mapping retain their fixed version. The comparison between consecutive plans uses Debian version ordering for advancement and exact identity for a change. A fall in a proposed version can occur when the archive or resolver changes, even though each individual plan respects the installed baseline.

| Series | Start | End | Cloud profiles |
| --- | --- | --- | --- |
| `focal` | 2023-04-01 | 2025-03-31 | Ubuntu 20.04 server and minimal |
| `jammy` | 2023-04-01 | 2026-11-30 | Ubuntu 22.04 server and minimal |
| `noble` | 2024-06-01 | 2026-11-30 | Ubuntu 24.04 server and minimal |
| `bookworm` | 2023-07-01 | 2026-05-31 | Debian 12 genericcloud |
| `trixie` | 2025-09-01 | 2026-11-30 | Debian 13 genericcloud |

The primary engine is `apt` with scope `security`. The base release is always included. `both` adds the Ubuntu updates pocket. `candidate` projects the maximum available or installed version of each name independently. The `desktop` rows use the projection on a live-media manifest. `expanded` uses APT with `--with-new-pkgs` for the `add` and `addboth` variants. Each trace has a separate queue and test capacity.

A request is one template and day with one or more preinstalled names advancing to a version available in the security pocket. This includes a version common to two pockets. A background change may invalidate a test without creating a request. The first day establishes the reference. In a daily run of N days indexed from 0, events through N−1−D are scored for deadline D. All changed plans through N−1 remain visible. The drift analysis instead covers every selected start with h ticks of follow-up. The duration grid holds the last eligible request date constant at N−1−28.

## How the policies run

A request on date a can be covered by a test started between a and a+D−h, inclusive. The first promoted cut in or after this window determines latency, including late completions. A test started on s occupies [s,s+h). A change on s+h arrives before the release decision. Any change in (s,s+h] incurs an exception if that test is promoted. When there are no quiet eligible starts, a request is forced. A forced request differs from a request with no eligible start on the calendar.

| Name | Decision |
| --- | --- |
| `StageBound` | Start on the first eligible date. On a change, restart at the next eligible date if all pending deadlines permit. Otherwise reserve the prior test for promotion, record the limiting request and admit any new request separately. |
| `restart` | Discard and restart on every change. A late request stays in the queue. |
| `guarded` | Apply the restart test with a single slot. Wait for any reserved test to finish before starting another. |
| `immediate` | Freeze as soon as a slot is free and there is a request. Always finish. |
| `batch` | Wait until the last start of the oldest pending request. Always finish. |
| `P5.k`, `P7.k` | Freeze nonempty batches on start dates congruent to k modulo five or seven days relative to 1970-01-05. The seven-day period can miss deadlines. |
| `W0` through `W6` | Prefer release on Monday through Sunday, respectively, moving a release to the oldest deadline when the desired day is too late. |
| `Oracle`, `Oracle1` | Minimize exceptions, promotions and total delay in lexicographic order. The suffix 1 imposes one slot. |
| `Protect`, `Protect1` | Insert the number of requests first served by an exception immediately after exception count in that ordering. |

The offline graph chooses the next cut after the previous one. It accounts for exactly those unserved dates through the new cut. Only the offline policies, the retrospective checks and the summaries have access to later changes. The scheduling code in `src/schedule.py` is independent of version comparison and package data.

## Interpret the CSV files

Use the combination of `series`, `profile`, `engine` and `scope` when joining trace-level files. Dates use ISO format. Boolean indicators are integers. Pipe-separated values list names or identifiers. Unless otherwise stated the main interval is h = 3 days and D = 7 days.

| CSV stem | Contents |
| --- | --- |
| `totals` | Pooled counts by distribution, scope, engine, template group and policy. Repeated panel fields give the same denominators across policies. Date counts collapse coincident days. `max_peak` is the largest individual peak. |
| `archive` | Day counts, distinct raw files and projected archive states by pocket. A base pocket may be shared between views. |
| `inventory` | Installed and changing names, transitions, trigger counts, notice links and differences from the per-name maximum. `plan_days` sums proposed upgrades over image-days. |
| `states` | Daily SHA-256 of the sorted upgrade records, plus change and request indicators. |
| `transitions` | Old and new version, source record, security-pocket advancement and notice IDs per changed binary. `prior_available` also counts the installed fallback. |
| `drift` | All possible starts and advancement starts at 1, 3, 7 and 14 days. `different` counts endpoint changes, `changed` any path change, `returned` a changed path ending where it started. `same_binary` includes mixed cases. `other_only` excludes them. |
| `dependencies` | For each APT advancement start with three days of follow-up, overlap with contributing names, source siblings, direct and transitive dependencies and dependents in the initial selected plan. Installed alternatives and providers are included, ignoring version constraints. The graph is structural. |
| `policies` | Deadline failures, promotions, tests, time in slots, peak concurrency and first-coverage delays per policy. `delay` is a sum over observed completions. Divide by `triggers−censored` for their mean. `requests_exposed` counts first coverage by an exception. |
| `requests` | Each fully observed admission and its deadlines, notice flags, forced status, witness status, selected cut, number and dates of quiet starts and delays under every policy. `weekday` uses Monday = 0. Filter `in_sweep=1` for the common 28-day cutoff. The fields `forced_3_6`, `forced_4_7` and `forced_4_8` vary the test duration and deadline respectively. A value of −1 marks incomplete eight-day follow-up. Compare `forced=0` with `forced_4_7=1` to find the newly forced group, then count its sole quiet dates by weekday. |
| `releases` | Batch composition per promoted cut, changed and requested names, intervening dates, releases below a requested floor and prior choices disappearing from the lists. `days_behind` counts observation ticks from the first change through promotion inclusively. |
| `standby` | Advance notice with backups. `alerts` counts distinct notices, `lower` the disjoint windows, `unused` the notices without an exception, and `extras` the extra tests. `starts_lower` and `work_lower` give lower bounds for universal policies attaining both the minimum number of alerts and the minimum number of exceptions. `work_gap` is the distance above that bound. `hold_` fields measure the alternative allowing a completed result to wait. `held` counts delayed releases, `held_ticks` the total wait and `max_hold` its maximum. `held_requests` and `held_request_ticks` count the affected requests and their cumulative wait. `changed_while_held` counts holds with at least one further plan change after completion and through release. |
| `backup_work` | One row per backup, with slack, first intervening change if any, actual backup interval, promotion flag and incremental work bound. `extra_lower` counts only work beyond the original lower bound, so it may differ from `backup_work`. |
| `decision_tree` | Independent solutions for all nine-tick lead cases. `necessary_starts` and `additional_lower` sum the extra starts and the extra work bound over histories. `work_bound_tight` counts histories where the lower bound is the actual minimum. `backup_work_optimal` counts histories where the backup rule attains that minimum. |
| `alert_windows` | Per-lead certificates. Each row gives the witness interval from `arrival` to `last_start`, original trial and completion, the trial for which the alert is raised, its time, latest possible notice, whether the promotion requires approval, and the actual promotion date. |
| `reviews` | Advance notice for each trial that could require an exception under StageBound. For a given `lead` in days, `alerts` is the number of distinct trials needing a reviewer on standby. `known` counts reservations already certain at the cutoff. `late_if_wait` counts reservations learned too late to give that notice. Other alerts resolve as current releases or cancellations. |
| `conflicts` | Witness windows with the observed blocking event for every legal start. The first and last possible start belong to the same window. |
| `work` | Tentative and reserved tests, their occupied ticks and whether the test led to promotion. A canceled test may have occupied its entire nominal duration. |
| `effort` | Mandatory tentative work (`prefix`), additional completion lower bound, achieved time, difference from the bound, occupied and overlapping days. The bound applies to causal controllers guaranteeing the minimum exception count on every continuation. |
| `guard` | Request-level feasibility of a floor on requested versions plus stability of just those names. `without_guard` counts requests with no qualifying individual start. `without_quiet` also requires whole-plan stability. Fields starting with `joint_` and `serial_` give the offline optimum requiring a floor and name stability at first coverage for every assigned request. Values of −1 mark infeasibility. The cut list is in chronological order. |
| `sweep` | Matched 28-day tail exclusion. For each duration in 1–7, 10 and 14, deadlines run from the duration through 14, plus 21 and 28. `serial_misses` and `serial_exceptions` describe Guarded, while `serial_optimum` of −1 indicates no timely offline schedule in one slot. For a pooled comparison group by duration and deadline after selecting the six Ubuntu security APT histories. Any −1 makes the group infeasible with one slot per template. Sum the other columns. Count a tie only when Guarded has zero misses and matches the approval minimum. |
| `calendar` | Daily, weekday and seven weekly promotion calendars. `infeasible` counts empty windows. Other outcomes concern only eligible requests. `weekly0` indicates a Monday release. |
| `sensitivity` | Notice-based subsets, early slices of a template history, heterogeneous deadlines and release-before-change ordering. The mixed case shortens the deadline to five days on retrospectively CVE-linked requests. |
| `matched` | Union of request dates for paired traces. `shared` counts exact advancing name and version matches. A forced flag of −1 marks the side with no request. |
| `timestamps` | Signed Date offsets from the nominal lookup in seconds. `late_changed` requires a positive offset and a change of file from the previous observation. |
| `openings` | Same twice-daily observations and admissions, with starts at midnight, noon or either. `additional_forced` counts requests newly forced relative to both openings. `offline_exceptions` comes from the independent graph optimization. Work and delay use half-day ticks. |
| `timing` | Daily, earlier signed-date, noon, twice-daily, combined adjusted, old and refreshed Ubuntu templates. Half-day traces use six ticks for tests and fourteen for deadlines. `baseline_differences` of −1 means an equal-length day-by-day comparison was omitted. |
| `weekly` | Weekly release comparisons under earlier, noon and combined aligned clocks at D = 9, with one eligible weekly date per request window. |
| `additional` | Upgrade plans permitting new dependencies. `installed` retains the base admission rule. `all` also admits new security dependencies. |
| `additional_transitions` | Changed names in expanded plans, including entries and exits. Empty version strings denote absence. |
| `simulations` | Distinct solver inputs and the number of profile-specific simulations for each configuration. Timing and aligned entries count only additional archive states. `states` and `simulations` refer to projected inputs. `full_states` counts distinct combinations of uncompressed full indexes. `full_simulations` counts those combinations by profile and `full_matches` counts agreements of complete selected plans. |
| `controls` | Full status and unabridged index comparisons at the first, middle and last observations of 32 configurations. Every row matches the projected selection exactly. |
| `exhaustive` | Direct subset enumeration on nine-tick histories with variable deadlines. |
| `calendars` | Seven-tick histories crossed with all opening calendars, plus counterfactual deletion of mandatory starts. |
| `charged` | Six event ticks with common window widths from one to five, checking joint minimization of approvals and the number of requests first served by them. |
| `named` | Six ticks with two distinct names. Checks the constrained first-coverage solver against direct enumeration. |

## Notice flags

`linked` means an exact Ubuntu binary or Debian source match. `listed` narrows Ubuntu matches to the names explicitly listed for a release. `cve` requires a linked notice with a CVE. `prior` also requires the notice date to precede the request. On Ubuntu, `listed_cve` requires one matched notice both to list the advancing binary explicitly and to include a CVE. `listed_prior` imposes both conditions and a strictly earlier notice date on the same record. The Ubuntu-only `kev` flag indicates a notice that carries at least one CVE in the frozen KEV catalog. `kev_prior` requires both dates to be earlier. These are retrospective diagnostics. Multiple IDs on a notice do not establish which particular identifier applies to an installed binary.

## Advance notice

A review is specific to a trial. On the daily calendar, the latest feasible start for the batch is the smallest of its member limits. At positive lead g, check each test from s just after processing changes at s+h−g. Notify if the test is still active and its batch limit is less than s+h. A change exactly at completion would otherwise force a reservation without the required notice. When the limit is at least s+h, any intervening change allows a restart. The code tests the alert against an explicit continuation of each observed prefix. The zero-lead case counts only actual exceptions. This exercise conditions on the specified controller and makes no assumption about review effort or actual consent.

In `src/standby.py`, an active test from s reaches its last start R strictly before completion. Write d = R−s. Start a backup if d ≥ g or d > h−g. If d < g, alert at R for the backup if present, otherwise for the original. If a change forces a reservation and no notice has been given, alert for the original when time permits and otherwise for the backup. Release the announced trial, discarding the other. If the original finishes current, release it and discard any backup. For each lead g, every originally exceptional batch needs a notice. A current batch with fewer than g ticks between its first successful start and last permissible start also needs one. A change at the original completion could force its entire window after the alert cutoff. All these windows are disjoint and appear in `alert_windows.csv`. The program checks every lead against the lower bound on the nine-tick histories.

For a necessary backup, let q be the first change after s, or infinity. The extra work bound is min(q,s+h)−R unless s+h−g < q ≤ s+h, when it is q−s. In the latter case the backup must finish. The original work bound already allows as much as h−(q−s) toward the full test. This accounts for overlap between the two lower bounds.

`src/retention.py` studies an alternative contract. When the passing result can be retained after completion, alert for the original at R if d < g and otherwise upon reservation. The original can be held until the alert has had its full lead time without booking another test slot. For every admitted request the program checks the actual release against its own deadline. It checks all changes through that date, including those while the test result is held.

## Independent checks

`src/exhaustive.py` evaluates ordinary schedules by enumerating cut subsets, independently of interval packing. Variable deadlines allow immediate starts or three ticks of slack, clipped at the last possible start. The calendar experiment uses two ticks of slack. For each attempted cut, `src/effort.py` constructs a continuation with that cut as the only quiet way to serve a pending request, then invokes the offline solver again with that cut forbidden. The common-width six-event design covers all ternary strings of unchanged, background and request events, followed by silence. These three designs use test lengths from one to six ticks. A fourth design checks a veto on changes to the requested name over six ticks. It enumerates four event types (quiet, background and either of two named advances), test lengths from one to four, and deadlines allowing up to two ticks of slack. Only advances with enough time for testing create requests.

The decision tree in `src/decision_tree.py` uses the same nine-tick input alphabet. It first solves for the smallest exception and alert counts separately on each path among policies able to meet deadlines on every path. With unlimited capacity and no test cost, starting every useful trial is safe in this first pass. A call can be delayed to its cutoff without increasing the number of calls. Each release choice and cutoff alert is made after seeing that day's event. Backward induction keeps an action only when every possible next observation still has a feasible continuation. The second pass imposes both minima at every leaf, explicitly branches over retained and newly started tests, and minimizes starts and occupied ticks separately for each leaf. Different policies can realize the individual minima. The solver uses only the event alphabet and the feasibility conditions. It calls the scheduling implementations for comparison after both passes.
