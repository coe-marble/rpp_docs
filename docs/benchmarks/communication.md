# RPP and ROS 2 communication benchmarks

Use these experiments to measure complete application paths on one Linux host.
Use the [execution suite](execution.md) for native dispatch, guarded access,
component hierarchy scaling and mixed-language pipelines.

| Case | Source | Responder | Placement |
| --- | --- | --- | --- |
| `cpp_native` | C++ | C++ | One process |
| `python_native` | Python | Python | One process |
| `cpp_subprocess` | C++ | C++ | Two processes |
| `python_subprocess` | Python | Python | Two processes |
| `cpp_to_python` | C++ | Python | Two processes |
| `python_to_cpp` | Python | C++ | Two processes |

## Choose the comparison

| Question | RPP | ROS 2 |
| --- | --- | --- |
| What does same-process execution cost? | A script calls two native plugins directly | Two nodes in a single-threaded executor, using a service or topic echo |
| What does synchronous cross-process request/reply cost? | Cap’n Proto RPC over loopback TCP | Typed Echo service with matching request and response fields |
| How does a reliable topic echo compare? | The same synchronous baseline | Request and reply topics, volatile, reliable, keep-last 64 |
| How does a sensor stream behave? | No one-way endpoint in this suite | Independent publisher and subscriber, with reliable or sensor QoS |

The reliable workloads have one request outstanding. Both legs carry a
`uint64` sequence and the same byte payload. ROS services use the default
reliable, volatile depth-10 profile. The native C++ topic echo transfers
ownership within the process. Python nodes and services use the ROS middleware.
The separate ROS processes use the selected RMW, which can choose its own
transport. Keep the RMW and its configuration fixed across repetitions.

Only the cross-process service comparison closely matches the RPC interaction.
Native calls and executor callbacks do different work. These experiments
cannot isolate DDS overhead, prove end-to-end zero copying, or establish
a general framework speed advantage.

## Prerequisites

Use Linux with `/proc`, ROS 2 Lyrical or a compatible ROS 2 installation, and
an installed RPP Python development environment. Source a current RPP C++
overlay built from the same checkout as the Python runtime. The registration
step needs the RPP development toolchain, including its supported Cap'n Proto
version. The C++ drivers and registered plugins should use Release builds.

The commands below use the development image workspace at
`/workspaces/rpp/ros2_ws`. Substitute your current checkout and overlay paths
when running on the host. Activate your normal RPP Python
environment as well if it is a virtual environment. It needs access to
the sourced ROS Python packages.

## Prepare and build once

From `/workspaces/rpp/ros2_ws/src/rpp_dev`:

```bash
source /opt/ros/lyrical/setup.bash
source /workspaces/rpp/ros2_ws/install/setup.bash
export RPP_BENCH_ROOT="$HOME/.cache/rpp-communication-v2"

python3 src/rpp_demos/benchmarks/communication/prepare.py \
  --state "$RPP_BENCH_ROOT/state"

colcon --log-base "$RPP_BENCH_ROOT/log" build \
  --base-paths src/rpp_demos/benchmarks/communication/ros2 \
  --build-base "$RPP_BENCH_ROOT/build" \
  --install-base "$RPP_BENCH_ROOT/install" \
  --packages-select rpp_communication_benchmarks \
  --cmake-args -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release \
    -DRPP_BENCH_HOME="$RPP_BENCH_ROOT/state/home"

source "$RPP_BENCH_ROOT/install/setup.bash"
```

`prepare.py` explicitly generates and compiles registered RPP interfaces and
plugins. It creates a new state directory, copies the example library, and
creates isolated script/workspace configurations. It does not modify your
regular RPP home. Preparation refuses to overwrite an existing state. After changing the contract or plugins, prepare a
new state directory and rebuild the C++ driver against that state's headers.
`--cpp-core /path/to/lib` can select the RPP shared library directory explicitly.

If you need to build the RPP runtime from this checkout first, do that before
preparation and source its overlay. For example, using a separate prefix:

```bash
colcon --log-base "$RPP_BENCH_ROOT/runtime-log" build \
  --base-paths src/rpp_cpp \
  --build-base "$RPP_BENCH_ROOT/runtime-build" \
  --install-base "$RPP_BENCH_ROOT/runtime-install" \
  --packages-select rpp_cpp \
  --cmake-args -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release
source "$RPP_BENCH_ROOT/runtime-install/setup.bash"
```

Rebuild the benchmark package and source the new installation for the
`Echo.srv` interface and version 2 worker protocol. Existing generated adapters
also need to include the [RPC lifetime fix](../component_connection.md#c-rpc-result-lifetime).
The runner checks worker metadata before opening the timed window.

## Run the full sequence

From `/workspaces/rpp/ros2_ws/src/rpp_dev`, start setup and the suite with
one command. The manual preparation steps above are optional.

```bash
bash src/rpp_demos/benchmarks/communication/run_all.sh
```

The launcher uses `$HOME/.cache/rpp-communication-v2` independently of
`BENCH_ROOT`. Supply `--root /path/to/communication-root` for a different
cache. It runs `communication/setup.sh` to prepare missing state and build
the benchmark incrementally, then sources the installation. For setup alone
run `bash src/rpp_demos/benchmarks/communication/setup.sh`. See the
[common launcher guide](README.md#run-the-four-rpp-demos-suites).

| Phase | Workload | Default runs |
| --- | --- | ---: |
| Quick | All six arrangements, 1 MiB at 30 Hz, both buffer policies | 36 |
| D1 | Original three workloads, RPP, ROS service and topic echo | 540 |
| D2 | Nine sizes at 30 Hz across four process pairs, RPC and service | 720 |
| D3 | 1 MiB at 10, 30, 60, 100, 200 and 400 Hz, RPC and service | 480 |
| D4 | Reused and fresh C++ sender buffers at 1 and 10 MiB | 360 |
| D5 | Python sync and async RPC with reply bytes and views, ROS service and topic echo | 240 |
| D6 | One-way reliable and sensor ROS streams, 1 and 10 MiB | 160 |

Quick uses one repetition with 1 s warmup and 2 s measurement. D1–D6 use
ten repetitions with 2 s warmup and 10 s measurement. Plan for at least
8 h 42 min including the default pauses, plus worker startup, discovery,
shutdown and reporting. Run one sequence at a time on an otherwise idle host.

The launcher pauses 60 s after quick and between experiments. Within an
experiment it pauses 15 s after each complete randomized repetition except
the last. All workers have exited before each pause. This keeps the idle
intervals outside CPU and timing samples. A fixed pause gives the host time
to cool but does not guarantee a particular temperature. Set either delay to
zero to disable it. Calling `run.py` directly defaults to no block cooldown.

```bash
launcher=src/rpp_demos/benchmarks/communication/run_all.sh
bash "$launcher" --dry-run
bash "$launcher" --quick-only
bash "$launcher" --cooldown 120 --block-cooldown 30 --through D5
bash "$launcher" --from D3 --through D4 --repeats 5
```

Every launch reserves `results`, `results (2)`, `results (3)` and so on in
the communication root. `sequence.log` records commands, pauses and progress.
Each phase has its own console log and results directory. If a phase reports
failed measurements, the launcher continues through the remaining phases.
The final exit status is 1 if any step failed. See `sequence_failures.json`
for log paths and each phase's `failures.json` for individual failures.
For example, `--from D3` runs quick again and starts D3 from its first
repetition, leaving all earlier outputs intact.

For two-process topic echoes, both processes confirm discovery of the request
and reply endpoints before the first probe. If the runner's watchdog expires
while waiting for `ready.json`, it can restart the workers up to three times
for that same repetition. Each retry uses a fresh topic and directory.
`retries.json` links the timed-out attempts to their retries. Set
`--startup-retries 0` to disable retries. Once the runner releases the timed
workload, it keeps the outcome, including timeouts and zero deliveries.

The reports count **initial startup timeouts** once per affected repetition,
including those that later succeeded. **All startup timeouts** counts each
watchdog expiry while waiting for `ready.json`, including retries. A run
that succeeds on its third attempt contributes one initial timeout, two
startup timeouts, and one measured run. Startup timeouts provide no evidence
of per-message latency or delivery during the timed window.

## Plan and run an individual experiment

The default matrix consists of 270 runs across six arrangements, three
profiles, five repetitions and three methods. Each repetition contains all
conditions in shuffled order. The default seed is 17. Each run has two seconds
of warmup and a ten-second measurement window. Existing output names receive
a numbered suffix. Add `--plan` to inspect the matrix without launching
workers or requiring prepared state.

```bash
bench=src/rpp_demos/benchmarks/communication
python3 "$bench/run.py" --state "$RPP_BENCH_ROOT/state" \
  --output "$RPP_BENCH_ROOT/quick" --case python_native \
  --profile small_fast --duration 3 --warmup 1 --repeats 1

python3 "$bench/run.py" --state "$RPP_BENCH_ROOT/state" \
  --output "$RPP_BENCH_ROOT/reliable" --buffer-policy reuse fresh --repeats 10
```

| Default profile | Payload per leg | Target Hz |
| --- | ---: | ---: |
| `small_fast` | 64 B | 10000 |
| `medium` | 1 MiB | 100 |
| `large_slow` | 10 MiB | 30 |

The defaults change size and frequency together. To study size, use
`sweep.json`, which spans 64 B to 10 MiB at 30 Hz. To study frequency, select
one size and pass several rates. Combining both options crosses the two axes.
For example, the following commands isolate payload size in both mixed
directions and frequency at 1 MiB.

```bash
python3 "$bench/run.py" --state "$RPP_BENCH_ROOT/state" \
  --output "$RPP_BENCH_ROOT/size" --profiles "$bench/sweep.json" \
  --case python_to_cpp cpp_to_python --ros-protocol service --repeats 10

python3 "$bench/run.py" --state "$RPP_BENCH_ROOT/state" \
  --output "$RPP_BENCH_ROOT/rate" --profile medium --rate-hz 10 30 60 100 \
  --case python_to_cpp cpp_to_python --ros-protocol service --repeats 10
```

### Compare C++ RPC buffer ownership

Build and source the updated `rpp_cpp` and `rpp_plugin_registrator` packages.
From `src/rpp_dev`, use one fresh fixture and the same binaries for both runs.

```bash
bench=src/rpp_demos/benchmarks/communication
root=$(mktemp -d)
bash "$bench/setup.sh" --root "$root"
source "$root/install/setup.bash"
for mode in 0 1; do
  RPP_RPC_BORROW_DATA=$mode python3 "$bench/run.py" --state "$root/state" \
    --output "$root/mode-$mode" --backend rpp --case python_to_cpp cpp_subprocess \
    --profile medium large_slow --rate-hz 30 --repeats 5
done
```

The C++ runtime reads `RPP_RPC_BORROW_DATA` once at library load. The default
(`0`) uses the stock two-party transport and generated setters. Setting it to
`1` enables the experimental transport and serializer together. Each run
records the environment setting in `environment.json`. Compare delivery,
missed releases, RTT and CPU per delivery at the same payload and rate.

On the echo path, the C++ responder can reuse immutable incoming byte buffers
of at least 64 KiB with whole-word length. The threshold is a heuristic from
the loopback sweep, where the two paths were close to break-even at 64 KiB.
Small incoming segments skip ownership tracking. When no eligible input is
live, generated adapters use the original setters. The outgoing message retains
the input storage through transmission. Locally constructed requests and
unaligned buffers use copying. Python reply access is a separate variable
controlled by `--include-python-view`.

### Backend selection

Use `--backend rpp` or `--backend ros2` to select one framework.
`--ros-protocol service topics` is the reliable default. The baseline runs
once per condition, even if both ROS mechanisms are selected. Explicit binary
paths can be supplied with `--cpp-rpp` and `--cpp-ros`.

### Compare Python sync and async calls

Use `--rpp-python-mode sync async` with `--case python_to_cpp python_subprocess`.
The standalone runner defaults to sync. D5 runs both modes and both reply
access methods. Regenerate the benchmark state after updating the adapter
generator. Each mode sends one request at a time and awaits the reply before
releasing the next request. ROS baselines run once per workload and repetition.

Sync calls block the benchmark thread while the dedicated RPC loop runs.
Async calls run the timed window on the connection loop and await the public
`exchange_async()` method. Only this fixture's short, synchronous source
echo runs there. Keep blocking plugin work off the transport loop.
The async scheduler uses Linux timerfd when Python exposes it and falls back
to asyncio timers otherwise. Check missed slots alongside latency at high rates.

For a separate single-host Fast DDS run, prefix the runner command with
`FASTDDS_DEFAULT_PROFILES_FILE="$bench/fastdds-shm-64m.xml"`. This optional
profile disables built-in network transports and uses a 64 MiB shared-memory
segment. Keep default and tuned runs in separate result directories.

### Match application buffer ownership

- `reuse` prepares the packet before timing. The C++ intra-process ROS topic
  sender moves its packet and checks that both the message and storage pointers
  return unchanged. The separate-process sender publishes by const reference.
  RPP passes a reader. Transport and adapter allocations remain in scope.
- `fresh` allocates a new application packet and fills its payload with
  `0x5a` inside each timed operation for both frameworks. These results have
  their own tables.
- Preflight checks the entire payload. Timed replies check sequence, length,
  first and last byte. The work represents echoing a buffer. Image processing
  would require a separate workload.

For a separate diagnostic, add `--include-python-view` to a run containing a
remote RPP Python sender. It keeps the standard bytes path and adds a
separate RPP column using a read-only reply view. Keep the same pycapnp
version for both. [pycapnp 2.3.0](https://pypi.org/project/pycapnp/2.3.0/)
fixed a leak in `get_data_as_view()`, so this diagnostic requires that version
or later. A difference measures the effect of reply access in this workload.

### Measure streams separately

```bash
python3 "$bench/run.py" --backend ros2 --ros-protocol stream \
  --ros-qos reliable sensor --case cpp_subprocess python_to_cpp \
  --profile large_slow --output "$RPP_BENCH_ROOT/streams" --repeats 10
```

`--ros-qos sensor` alone selects a one-way best-effort stream with depth five
and volatile durability. The publisher waits only for discovery and preflight.
There is no per-frame reply wait. Publishing can still block under middleware
backpressure. Native C++ stream reuse can incur an internal copy because
ownership never returns to the sender.

A receiver thread records callback entry times using the same host monotonic
clock. Probe sequence zero and warmup sequences with the high bit set are
excluded. Measured sequences start at one. `received.csv` records arrivals.
Only the first arrival per published sequence through the cutoff counts.
The cutoff is the source window end plus `--drain`, default 0.2 s. A missing
frame could have arrived after the cutoff. The report separates these frames
from skipped releases, duplicates, out-of-order deliveries and arrivals later
than one period. A missed probe is visible even if later frames arrive.

## Interpret the results

The schedule starts at index zero and excludes the window end. Each release
is calculated from the origin. At 30 Hz over ten seconds there are 300
intended releases. Workers skip expired releases and avoid catch-up bursts.

| Metric | Definition |
| --- | --- |
| Requested Hz | Commanded release frequency |
| Offered Hz | Actual attempts divided by the full source window, including overruns |
| Delivered Hz | Successful replies or unique arrivals divided by elapsed time, including stream drain |
| Completed load | Deliveries divided by intended releases, including skipped slots |
| Within one period | Deliveries by scheduled release plus one period, divided by intended releases |
| RTT | Start of source work through returned payload validation |
| One-way age | Start of source work to first receiver callback entry |
| Scheduled latency | Completion or callback entry minus the scheduled release |
| Logical payload volume | Successful payload bytes per second, both legs for replies and one for streams |
| CPU per delivery | Total endpoint CPU time across measured runs divided by successful deliveries |

The reply budget `--reply-timeout` defaults to two seconds and applies equally
to RPP and ROS reliable calls. It scores elapsed time after completion. A
late reply remains in the observed latency distribution and counts as a
budget miss. Neither side cancels a call when the budget expires.
`--watchdog-slack` bounds stalls beyond the measurement window. An aborted
run without a complete trace is reported separately. An exported run with
zero deliveries contributes its full exposure, attempts, scheduling misses
and CPU time. Such runs also set a nonzero runner exit status.

Read completion and tail timing together. Mean latency weights successful
observations. The report shows the range of run means, median of per-run p50
and p99 values, and largest observed latency. These are descriptive statistics.
Missing exports and missed probes stay visible. A small successful RTT can
coexist with poor delivery. The report makes no automatic winner selections.

CPU snapshots bracket the measured phase, including stream drain and a small
coordination interval. They include both endpoint process trees and exclude
the runner, external middleware daemons and trace export. Separate process
CPU times can overlap. Unstable or unexpected process counts make CPU totals
unavailable. The report flags runs consuming fewer than ten Linux CPU ticks.
Serialized equivalents use one standalone message size and exclude RPC,
DDS, network headers and retransmissions. Native calls have no wire traffic.

## Preserve and reanalyse evidence

`report.html` and `report.md` show workload summaries and individual runs.
`summary.csv` and `summary.json` contain measured runs. `comparison.json`
matches conditions by repetition. `aggregates.json` contains pooled counters
and run-level statistics. `plan.json` and `failures.json` preserve the intended
matrix and failures. Each run includes its configuration, commands, logs,
phase timings, CPU records, loaded binary fingerprints and `samples.csv`.
Reports refresh after each repetition block.

`environment.json` records the seed, command arguments, processor, affinity,
package versions, middleware settings, repository revisions and change
fingerprints, generated files and worker hashes. Compile commands are
available when exported by the CMake generator. Review missing entries and
preserve local source changes alongside the data. A hash identifies an
artifact but cannot reconstruct it.

To recompute the saved experiment without changing its files, use a fresh
destination outside the archive.

```bash
python3 "$bench/report.py" /workspaces/rpp/ros2_ws/full-results \
  --output "$RPP_BENCH_ROOT/archive-reanalysis"
```

Without `--output`, reporting updates summaries in place. Historical traces
retain the original sender work and timeout policies. Reanalysis corrects
slot counts, rate denominators and zero-delivery aggregation. It cannot
remove the old C++ copy, turn best-effort echoes into streams, or supply
a typed service baseline. Use new measurements for those comparisons.
