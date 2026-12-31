# StageBound

StageBound replays security update schedules for fixed cloud images. A request arrives when an installed binary advances to a version available from the security archive. A test freezes an upgrade plan. If that plan changes during testing, promoting the tested image costs one currency exception. StageBound tracks the latest admissible start and produces a disjoint set of deadline windows certifying the minimum number of exceptions.

The experiments compare schedules with identical input histories, verify the results against offline solvers and enumerate short histories. All primary observations, installed inventories, package-manager selections and security-notice links are in `data/`.

## Citation

Yavas, C. E., Mead, N. R., Chen, L., & Shan, L. (2026). *StageBound experiments for security update validation* ([v1.2.0](https://github.com/cemildocuments/stagebound/releases/tag/v1.2.0)) [Software]. Zenodo. [https://doi.org/10.5281/zenodo.25846511](https://doi.org/10.5281/zenodo.25846511)

See [CITATION.cff](CITATION.cff) for machine-readable citation metadata.

## Reproduce the results

Use Python 3.12 in the repository root. The only required Python package is the pinned Debian version comparator. The main experiment and the regression tests run offline after installation.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m unittest discover -s tests -v
.venv/bin/python run.py --workers 4 --verify
```

On Windows, use `.venv\Scripts\python.exe`. Choose `--workers 1` for a sequential run or `--output PATH` for a separate results directory. Keep Python assertions enabled. The verification pass checks `data/SHA256SUMS` first, then compares each generated UTF-8 CSV with `expected.sha256`. Each output uses stable row order and LF endings. Output hashes depend on the contents of the data and code, independently of the results directory.

The reference run produces 35 CSV tables from 49 frozen input files. Allow about two minutes with five workers on the reference system. Run time varies with processor speed and available memory.

## Check the main counts

The primary replay uses six Ubuntu cloud templates, three days of testing and a seven-day deadline. Every template has its own test capacity.

| Quantity | Count |
| --- | ---: |
| Observed template-days | 5,968 |
| Three-day tests started separately on security advancement days | 1,163 |
| Tests encountering another change | 532 |
| Requests with seven-day follow-up | 1,147 |
| Requests with no timely current release | 29 |
| Minimum exceptional releases | 14 |
| Requests first covered by those releases under StageBound | 41 |
| Alerts with one day's notice under StageBound | 228 |
| Minimum alerts with backup tests | 20 |
| Extra tests to give this notice with immediate decisions | 218 |
| Additional occupied test-slot days | 334 |
| Completed tests held one day each if decisions can wait | 9 |
| Requests delayed by one day under those holds | 25 |

The resolver tables cover 18,086 profile-specific simulations on projected inputs. An independent run on original installed databases and complete indexes distinguishes 20 more profile-specific inputs. The verification pass compares all 18,106 recorded plan digests. A separate set of 96 checks preserves the full name-to-version mappings at three dates per configuration. A complete run checks all seven weekly release days and both daily event orders. It includes 47,844,672 short-history cut subsets and 368,640 advance-notice cases.

## Start with a single decision

The following example replays the first five changes of a December 2023 sequence on the Ubuntu 22.04 server template. Day zero is December 7. A three-day test must be released within seven days of each request. The change on day 5 makes it impossible to restart the test begun on day 4 for the request from day 0.

```python
from src.schedule import stagebound, verify

changes = [0, 1, 4, 5, 8]
latest = {day: day + 4 for day in changes}
out = stagebound(changes, latest, h=3)
verify(out, changes, latest, h=3)
print(out.cuts, out.witnesses, out.peak)
# [4, 8] [0] 2
```

A background change belongs to `changes` and has no entry in `latest`. To model a common release calendar, pass `allowed` as a set of legal **start** days. Subtract the test duration from each permitted release day. Each request must retain at least one legal start. The stream interface in `src/schedule.py` accepts ordered pairs of change time and latest start, with `None` marking background changes.

A second example shows how a backup test changes the time at which review can begin. A request on day zero has a last start on day four. A change on day five arrives at completion of the day-two trial. The backup started on day four finishes on day seven, allowing a reviewer to be called after the change becomes known.

```python
from src.standby import standby

run, alerts = standby([0, 2, 5], {0: 4}, h=3, lead=1)
print(run.cuts, alerts)
# [4] {4: 5}
```

## Read the outputs

1. Filter `results/totals.csv` to `Ubuntu, security, apt, cloud`, then compare policy rows. Each profile has its own test slots. `requests` counts admissions with full seven-day follow-up. `immediate_starts` counts all security advancement days with three days of follow-up for the separate drift calculation.
2. Open `results/requests.csv` to inspect individual request dates. Each policy column gives its delay in days to first coverage. A value of `-1` means no qualifying cut was promoted by the observation boundary.
3. In `results/conflicts.csv`, filter by image, scope, engine and arrival. Every row shows one legal replacement start and the first intervening change that invalidates it. The rows for one witness cover the entire window. Distinct witnesses have disjoint windows.
4. Use `results/work.csv` and `results/effort.csv` to distinguish canceled and completed work and to compare the observed work against the lower bound for causal policies.
5. Compare `results/reviews.csv` and `results/standby.csv` at the same lead. Each row of `results/alert_windows.csv` demonstrates why a separate alert is necessary, even for some tests that end with a current promotion.
6. In `results/backup_work.csv`, group by lead time and sum `extra_lower`. This gives a lower bound on extra test time if a test must be released or discarded upon completion. In `results/standby.csv`, the `hold_` columns allow a completed result to remain valid without occupying a test slot. The retained image can wait for review.
7. Check `results/decision_tree.csv` to compare each lead against independent finite decisions with a common observed past. The policy meets the minimum start count on every tested path. It need not minimize total test time on all paths.
8. To hold the event stream fixed while varying start times, sum `results/openings.csv` by `calendar`. Divide work by two to convert half-days to slot-days. These rows cover 1,236 requests for each calendar.
9. Check `results/simulations.csv`, `results/controls.csv`, `results/exhaustive.csv`, `results/calendars.csv`, `results/charged.csv` and `results/named.csv` for the full-input replay controls and finite scheduling experiments.

The [experiment guide](EXPERIMENTS.md) defines every policy, panel and output. [Input records and attribution](data/SOURCES.md) describes the source locations, archive dictionaries, checksums and notice joins.

## Optional independent checks

For a local resolver comparison, use an unprivileged Linux environment with APT 2.8.3, Bash, awk and standard command-line utilities. The reference setup uses the arm64 binary with target architecture amd64. The command prepares private status and archive lists from the frozen package records and invokes `apt-get --simulate`.

```sh
.venv/bin/python tools/apt_replay.py --sample 2 --workers 2
.venv/bin/python tools/apt_replay.py --workers 2
```

The first command checks up to two distinct inputs per configuration. The second checks all of them. APT versions can differ in upgrade policy and tie breaking. The tool checks complete name-to-version mappings against the frozen selections and signals a mismatch.

To verify original repository records, the next commands retrieve the first, middle and last lookups for each selected table. They check the frozen InRelease digest, the suite, signed date, package file size and digest, and the ordered field projection. Supply the appropriate distribution keyring to check the archive signatures with `gpgv` as well.

```sh
.venv/bin/python tools/verify_archive.py --series jammy --pocket security updates
.venv/bin/python tools/verify_archive.py --series bookworm --pocket base security \
  --debian-keyring /usr/share/keyrings/debian-archive-keyring.gpg
```

Use `--all` to check every selected lookup. This entails many archive requests. A local mirror is faster for repeated checks. With `--local PATH` the input layout is `indices/SUITE/YYYYMMDD.InRelease` and `lists/SHA256.xz`. Phase lookups use `indices/SUITE/YYYYMMDDThhmmssZ.InRelease`. Use separate roots for Ubuntu and Debian. Historical remote availability and the set of keys shipped by current keyring packages can change.

### Repeat a full-input comparison

To run APT on the unabridged public data, put the original compressed files in `lists/` under the local archive root. Copy each installed database from the corresponding disk image to a separate directory as `SERIES-PROFILE.status`. For the first Ubuntu 22.04 security case the databases are `jammy-server.status` and `jammy-minimal.status`. Use the same unprivileged Linux environment as for `apt_replay.py`.

```sh
.venv/bin/python tools/full_replay.py --series jammy --scope security \
  --local /path/to/ubuntu --status-dir /path/to/status --sample 1
```

The tool verifies the status file, compressed and uncompressed index digests, APT version and complete selected plans. Use `--start` to change the zero-based offset in first-occurrence order. Omitting `--sample` runs all remaining distinct inputs for the selected configuration. For `--scope refresh` use the newer pair of status files. [Source notes](data/SOURCES.md) give the archive paths, image records and solver settings. The offline command at the top of this file compares the stored results without any remote lookups.

## Interpretation and reuse

The measured events are changes in simulated upgrade plans for reproducible template rebuilds. A promotion means the tested cut was released under the specified policy. Test outcomes, emergency revocations, installation success, exposure on running systems and security impact require separate evidence.

The experiment code is under the [MIT license](LICENSE). The [source notes](data/SOURCES.md) credit Canonical, the Ubuntu and Debian communities and CISA, and specify the applicable upstream terms.
