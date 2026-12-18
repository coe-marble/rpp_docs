# Runtime replacement in simulation

Measure the time between useful outputs when a managed RPP instance changes.
The [fixture](../../../src/rpp_demos/benchmarks/replacement/cpp/worker.cpp) uses the concurrent
C++ script runtime, generated adapters and saved components. A lifecycle owner
controls one exclusive option slot. Two periodic threads call the selected
controller and an independent native sibling through RPP guards. Only the PI
workload, input and injected failures are simulated.

## Automatic setup and measurements

From `src/rpp_dev/src/rpp_demos/benchmarks/replacement`, run `./run_all.sh`
for automatic setup and ten repetitions of each case at both load levels.
Use `--quick-only` for a one-cycle check. The nominal phase covers eight cases. The faults
phase covers incompatible types, activation failure, an in-flight call
and external host loss. Use `--through nominal` to skip fault injection.
`./setup.sh` prepares the suite separately. See the [common launcher
options](README.md#results-cooldowns-and-restarts) for cooldowns and restarts.

## Manual preview and preparation

Start in the integration checkout's `src/rpp_dev` directory. Planning prints
the case matrix without creating files, loading RPP or launching workers.

```bash
export REPLACEMENT_DIR="$PWD/src/rpp_demos/benchmarks/replacement"
export REPLACEMENT_ROOT="$HOME/.cache/rpp-replacement"

python3 "$REPLACEMENT_DIR/run.py" --plan --output "$REPLACEMENT_ROOT/preview" \
  --case reference active stateful_cold stateful_warm in_flight \
  --load-percent 0 50 --cycles 3 --repeats 1
```

Use Linux with `/proc`, an RPP development environment with Python bindings,
pycapnp, `rpp_component_server_python`, and matching C++ and ROS 2 overlays.
The benchmark directory is excluded from normal colcon builds. Prepare a
fresh directory for each change to the plugins or their contracts.

```bash
source /opt/ros/lyrical/setup.bash
source /workspaces/rpp/ros2_ws/install/setup.bash

python3 "$REPLACEMENT_DIR/prepare.py" --state "$REPLACEMENT_ROOT/state"

colcon --log-base "$REPLACEMENT_ROOT/log" build \
  --base-paths "$REPLACEMENT_DIR/ros2" \
  --build-base "$REPLACEMENT_ROOT/build" \
  --install-base "$REPLACEMENT_ROOT/install" \
  --packages-select rpp_replacement_benchmarks \
  --cmake-args -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release \
    -DRPP_BENCH_HOME="$REPLACEMENT_ROOT/state/home"

source "$REPLACEMENT_ROOT/install/setup.bash"
```

Preparation copies and compiles the fixture library in an isolated RPP home,
creates the component folders and saves a script description. Supply
`--cpp-core /path/to/lib` to `prepare.py` for a nonstandard RPP installation.

## Run a pilot

First compare the same logical step across the uninterrupted reference, fresh
native targets and both language directions. Reused output names receive
a numbered suffix.

```bash
python3 "$REPLACEMENT_DIR/run.py" --state "$REPLACEMENT_ROOT/state" \
  --output "$REPLACEMENT_ROOT/pilot" --repeats 1 --cycles 3 \
  --case reference stateful_cold stateful_warm cpp_to_python python_to_cpp \
  --rate-hz 20 --load-percent 0 50
```

Then exercise lifecycle failures and the guarded-call boundary.

```bash
python3 "$REPLACEMENT_DIR/run.py" --state "$REPLACEMENT_ROOT/state" \
  --output "$REPLACEMENT_ROOT/faults" --repeats 3 --cycles 5 \
  --case incompatible activation_failure in_flight external_loss --hold-ms 75
```

**The external loss case deliberately exits its own Python server during a
call.** The worker supplies an opt-in marker path only for this case. The server
records its PID and exits without a reply. The worker records the failed call,
attempts deactivation and, on failure, requests an explicit unload. Inspect
`stop_lost_host`, `unload_lost_host`, `recover_native` and `close.json`. An
unrecovered slot or failed shutdown still produces a nonzero runner exit.

Omit `--case` for all 12 cases. For a longer memory series use, for example,
`--case reference inactive active composite stateful_warm --cycles 100 --repeats 5`.
Each repeat starts a fresh worker per case and load. A worker keeps the same
script and sibling for every cycle. It constructs a fresh source, measures
one operation, then releases the target entries before the next cycle.
External loss always runs once per worker. Increase `--repeats` to repeat it.
The default is five cycles and three independent repeats. A seeded shuffle
varies case and load order inside each repeat. `--timeout` bounds each
checkpoint and shutdown separately, with 60 seconds by default.

## Cases

| Case | Intervention | Evidence to inspect |
| --- | --- | --- |
| `reference` | Leave the native PI running across a no-op request. | Natural output spacing, sibling jitter and harness memory growth. |
| `inactive` | Unload, construct and configure a fresh native instance without activating it. | Individual phase times, new UUID and inactive state. Only the sibling runs. |
| `active` | Call `reload_component` on an active native controller. | Full rebuild cost, cold restart and output interruption. |
| `composite` | Reload a running parent that activates two PI children and averages their commands. | New parent and child UUIDs, active descendants and response after cold restart. |
| `cpp_to_python` | Switch to a prepared Python server with typed state. | Setup time, first command and guarded RPC latency. |
| `python_to_cpp` | Switch from the Python server to a prepared native controller. | Same state check and change in call time on the same C++ caller. |
| `stateful_cold` | Capture state and activate a prepared native target without passing it. | Expected reset and first-output error. |
| `stateful_warm` | Repeat with the captured integral in the typed activation payload. | Restored integral and first-output error at the same logical update. |
| `incompatible` | Try to load a different plugin type during execution. | Specific admission rejection and unchanged callable incumbent. |
| `activation_failure` | Activate a prepared target whose callback fails. | Both slot states at failure, explicit stop of failed target, reactivation of old UUID and recovery gap. |
| `external_loss` | Lose the remote source mid-RPC with a prepared native fallback. | Detection, deactivation result, sibling progress, recovery attempt and close result. |
| `in_flight` | Start a reload from a different thread while the last old call holds a guard. | Observed closed gate with a counted call, rejection during drain, completion before reload returns and rejection of the old UUID. |

Prepared switches exclude candidate load and configuration from the interruption
window. Those phase times are saved separately. A reload includes teardown,
construction, configuration and activation. For switches the application pauses
new target calls at a completed update before reading state. The sibling keeps
running. For reloads the worker continues trying the outgoing UUID until the
owner returns. During the in-flight trial it observes a closed gate before
holding the guard for the requested interval. The five-second drain timeout
does not bound lifecycle callback execution.

## Reading the evidence

Start with `report.md`, `failures.json`, `plan.json` and `environment.json`.
Each worker directory contains `config.json`, its command and log, numbered raw
cycle traces, `memory.jsonl`, `close.json` and `summary.json`. Check the raw
`before`, `at_failure` and `after` snapshots for the actual UUIDs, states and
admission flags. Unexpected results, timeouts, missing recovery and shutdown
failures flag the run. The runner continues to later cases. Completed traces
are retained even when a later cycle or shutdown fails.

- **Clock and work.** Both lanes use an absolute monotonic release grid, by
  default 20 Hz with six completed source calls before the request and six
  scheduled releases after resumption. With an inactive target the sibling
  triggers the operation. `--load-percent 0 50` specifies extra thread CPU
  time inside each guard as a fraction of a period. At 20 Hz, 50 adds 25 ms
  of CPU work per successful call in each lane. This is per-thread demand.
  Host utilization also depends on available cores, scheduling and RPC.
- **Duration.** `operation_ns` runs from the request through the decision,
  including state capture when used. `phases_ns` separates component setup
  and lifecycle calls. For external loss see `fault_detection_ns` for time
  from issuing the faulting call to observing failure.
- **Output gap.** A valid sample is a successful guarded call with a finite
  command. The report checks numerical correctness independently.
  `valid_output_gap_ns` spans the last old and first resumed outputs.
  One normal period is included. `gap_excess_ns` subtracts it with a floor
  of zero. For reference and admission the gap straddles the request.
  `gap_at_request_ns` also exposes a held call whose completion comes after
  the request. `request_to_output_ns` starts at the request.
- **Deadlines and interference.** Each release is due by its next period.
  A late result, unavailable call, application pause or expired release costs
  one miss. Pauses are a subset of invalid samples. Expired releases create
  holes in the trace and never cause catch-up bursts. Compare the sibling's
  miss rate, maximum gap and release-to-completion p99 against the reference
  at the same load. Both lanes have before, during, after and full-window
  statistics. A short operation may span zero scheduled releases.
- **State.** Unit error advances the integral by 0.125 per completed step and
  adds a proportional term of 0.5. The reference advances only on completed
  steps so scheduler losses remain a separate measurement. The reporter
  reconstructs the restored integral from the final getter and number of
  resumed steps. This keeps a diagnostic RPC out of the first command.
  `first_output_error` compares with the uninterrupted next step, while
  `output_jump` includes the normal step increment. All expected values are
  exactly representable in binary64.
- **Recovery.** `recovery_actions_ns` includes the owner's status inspection
  and explicit intervention. `recovery_to_output_ns` ends at the first valid
  resumed output. If none arrives, durations requiring that output remain
  null. Read `gap_lower_bound_ns` and `recovery_lower_bound_ns` through the
  observation cutoff. A process restart in another repeat never counts as recovery.
- **Memory.** Inspect worker RSS and per-process high-water marks before the
  first cycle and after each release of target entries. The table uses change
  since cycle one to reduce first-use effects. Short-lived server peaks between
  checkpoints are outside this measure. Compare against the reference and the
  full series before attributing growth to a leak. Loss trials have no comparable
  post-cleanup sample.

The first table reports descriptive medians across observed cycles. The second
separates setup cost and pre/post call time. Its sibling delta needs a
`reference` run at the same load in the same results directory. With short pilot
windows the empirical p99 is usually the maximum. Review flagged runs and
missing observations before interpreting them. For uncertainty estimates
use independent worker repeats as the sampling unit. Preserve the plan, overlays,
worker and fixture revision alongside the results.

## Limits of this experiment

The slot manager can leave the source inactive and the failed candidate in
error. The fixture records this before explicitly stopping the candidate and
reactivating the source. When deactivation fails after host loss, unloading
requires drained local calls and operating-system confirmation of child exit.
The runtime allows up to 50 ms for the child to become waitable after a failed
remote stop or cleanup. A live or unconfirmed host keeps the exclusive slot
blocked if it cannot be stopped. The benchmark explicitly activates its prepared
fallback with state captured before the fault. The runtime cannot reconstruct
unacknowledged changes made by the lost host.

The PI fixture transfers application-supplied integral state. In the ROS control
path, [begin_slot_operation](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/src/ros/control_script_node.cpp#L673)
pauses the worker and publishes a safe command.
[clear_outputs](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/include/rpp_control/detail/control_script_execution.hpp#L319)
clears realized feedback before the
[default handover factory](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/src/ros/control_script_node.cpp#L523-L544)
checks for previous control. Auxiliary history may transfer while previous
realized control is absent. This benchmark does not change that path. Establishing
actuator continuity requires a separate trace of safe commands, feedback validity,
the actual handover payload and the first driver-facing command after resumption.
A preserved integral alone cannot establish seamless replacement.
