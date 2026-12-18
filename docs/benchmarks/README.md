# Benchmarks

| Benchmark | What it measures | Instructions |
| --- | --- | --- |
| Execution | Native dispatch, slot guards, component tree lifecycle and Python/C++ pipeline placement. | [Execution benchmark](execution.md) |
| Replacement | Output gaps, state continuity, missed releases, recovery, sibling timing and memory across repeated runtime changes. | [Replacement benchmark](replacement.md) |
| Communication | RPP native/RPC calls and ROS 2 communication across Python/C++ processes. | [Communication benchmark](communication.md) |
| Costmap buffers | Extra ROS-to-RPP copy versus borrowed cells in a native C++ snapshot. | [Costmap buffer benchmark](costmap-buffers.md) |
| Localization | Estimate accuracy, CPU, allocations, and replay on recorded sensor data. | [Bag parity runbook](https://github.com/coe-marble/rpp_localization/blob/develop/test/robot_localization_parity/README.md) |

Execution, replacement, communication and costmap sources live in `rpp_demos/benchmarks`.
Localization tooling lives in `rpp_localization/test/robot_localization_parity`.
Each runbook gives the setup commands and explains its output.

## Run the four RPP demos suites

Start from the ROS workspace in a Linux development environment with your
RPP and ROS dependencies installed. These commands are independent options.

```bash
cd src/rpp_dev/src/rpp_demos/benchmarks
./run_all.sh --dry-run
./setup.sh
./run_all.sh --quick-only
./run_all.sh
```

`run_all.sh` calls each suite's `setup.sh` automatically. Setup creates
missing fixtures and performs an incremental Release build. An existing
fixture is reused. After changing a fixture or schema, select a fresh
`--root`. Setup alone never starts a measurement. A dry run previews setup
and measurement commands without creating output, building or sleeping.

The scripts locate the enclosing workspace's `install/setup.bash`. Set
`RPP_WORKSPACE_SETUP` to a different setup file for a separate overlay.
Otherwise a standalone checkout can use an already sourced environment.
They use the active Python environment, or activate `/opt/rpp-venv` if
available. Each suite sources its own installed overlay in a child shell.

| Order | Standalone launcher | Phase selectors | Default standalone cache |
| --- | --- | --- | --- |
| 1 | `./execution/run_all.sh` | `A`, `B`, `C` | `~/.cache/rpp-execution` |
| 2 | `./communication/run_all.sh` | `D1` through `D6` | `~/.cache/rpp-communication-v2` |
| 3 | `./costmap_buffers/run_all.sh` | `grids` | `~/.cache/rpp-costmap-buffers` |
| 4 | `./replacement/run_all.sh` | `nominal`, `faults` | `~/.cache/rpp-replacement` |

Replacement runs last because the external-loss experiment deliberately
stops its own Python host. The separately maintained localization benchmark
uses recorded data and has its own runbook.

The master reuses the standalone caches by default. A master `--root DIR`
instead places each cache under `DIR/<suite>`. On a standalone launcher,
`--root DIR` selects that suite's cache directly.

## Results, cooldowns and restarts

The master puts the four suite folders together under
`~/.cache/rpp-benchmarks/results`. Standalone launches save `results` inside
their own cache. Use `--output DIR` to change the destination without
changing setup. When a name is taken, the runner tries `DIR (2)`, `DIR (3)`
and so on. This also applies to direct `run.py --output` commands. Every
launch preserves previous and incomplete results.

Each suite starts with one quick check and defaults to ten repetitions
per full experiment. The default pauses are 60 seconds between experiments
or suites and 15 seconds between repetition blocks. No pause is included in
the measurement window. Use zero for either delay to disable it.

```bash
./run_all.sh --output "$HOME/paper/results" --repeats 5 --cooldown 120 --block-cooldown 30
./run_all.sh --from costmap_buffers --through replacement
./run_all.sh --from D2
./communication/run_all.sh --from D3 --through D5
```

The master accepts both suite names and phase selectors for `--from` and
`--through`. Both ends are inclusive. For example, after a D1 interruption,
`./run_all.sh --from D2` runs D2–D6, costmap buffers and replacement.
Each selected suite runs setup and its quick check again. Selected phases
start at their first repetition in a new results directory.

The launcher records failed steps and continues with independent phases and
suites. Failed setup skips that suite's measurements. A missing Python view
dependency skips D5 alone. Ctrl+C interrupts the sequence immediately.
After the last selected step, unresolved failures produce exit status 1 and
a `sequence_failures.json` with the affected steps, exit codes and log paths.
Consult each phase's `failures.json` for individual measurements. Communication
also records startup retries in `retries.json` when they occur.

## Comparing measurements

When comparing runs, keep inputs, configuration, requested rate, and build
profile the same. Record versions and hardware with the results. Compare the
amount of completed work alongside CPU and timing.

Localization worker CPU excludes replay performed on the ROS executor.
The [estimation guide](../interfaces/estimation/generic-estimation-and-localization.md#bag-comparison-and-measurements)
explains which CPU scopes and replay counters to compare.
