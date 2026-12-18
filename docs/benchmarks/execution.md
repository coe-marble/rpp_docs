# RPP execution benchmarks

Use this suite to measure the cost of a native plugin call, the effect of tree
shape on lifecycle and execution, and the cost of calling C++ stages from
Python. Use the [communication suite](communication.md) for payload sizes,
requested rates and round trips. The two suites use different workloads and
separate state directories.

## Automatic setup and measurements

From `src/rpp_dev/src/rpp_demos/benchmarks/execution`, use `./run_all.sh`
for automatic setup and ten
repetitions per configuration across A, B and C. Use `--quick-only` for a short check of all 34 configurations. Use `./setup.sh` to prepare
only. See the [common options](README.md#results-cooldowns-and-restarts)
for direct selection and numbered result directories. The commands below
also support manual operation.

## Inspect the matrix

From `/workspaces/rpp/ros2_ws/src/rpp_dev`, set the following paths. Use a new
directory for manual preparation. Results receive a numeric suffix on reuse.

```bash
export EXECUTION_DIR="$PWD/src/rpp_demos/benchmarks/execution"
export EXECUTION_ROOT="$HOME/.cache/rpp-execution"

python3 "$EXECUTION_DIR/run.py" --plan --suite native --repeats 1 \
  --output "$EXECUTION_ROOT/preview"
```

Planning reads the matrix and prints JSON. It creates no output directories,
registers no plugins and launches no workers. The full matrix contains 34
cases, with five independent worker processes per case by default.

## Prepare and build

Use Linux with `/proc`, an RPP development environment with Python bindings
and pycapnp, and matching ROS 2 and RPP C++ overlays. The C++ worker uses
`pluginlib`, `rclcpp`, `std_msgs` and the generated RPP stage contract.
Use Release builds throughout. The benchmark directory is excluded from
normal workspace builds.

```bash
source /opt/ros/lyrical/setup.bash
source /workspaces/rpp/ros2_ws/install/setup.bash

python3 "$EXECUTION_DIR/prepare.py" --state "$EXECUTION_ROOT/state"

colcon --log-base "$EXECUTION_ROOT/log" build \
  --base-paths "$EXECUTION_DIR/ros2" \
  --build-base "$EXECUTION_ROOT/build" \
  --install-base "$EXECUTION_ROOT/install" \
  --packages-select rpp_execution_benchmarks \
  --cmake-args -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release \
    -DRPP_BENCH_HOME="$EXECUTION_ROOT/state/home"

source "$EXECUTION_ROOT/install/setup.bash"
```

Preparation explicitly compiles the benchmark library in its own RPP home
and creates the workspace, nested components and script descriptions. It
refuses to overwrite a state directory. Use `--cpp-core /path/to/lib` when
the registrar needs an explicit RPP library directory. After changing the
stage contract, kernel, plugins or matrix, prepare a new state and rebuild
the worker against it. Avoid link-time optimization in the worker so the
plain and virtual calls remain separate from the measured loop.

## Run comparisons

Start with the call overhead. The default batch size is 65,536 calls for the
function and plugin paths and 128 invocations for the ROS executor path.

```bash
python3 "$EXECUTION_DIR/run.py" --state "$EXECUTION_ROOT/state" \
  --output "$EXECUTION_ROOT/native" --suite native --repeats 5
```

To isolate tree depth and branching at fixed size, select three shapes.

```bash
python3 "$EXECUTION_DIR/run.py" --state "$EXECUTION_ROOT/state" \
  --output "$EXECUTION_ROOT/trees" --case binary_100 deep_100 branched_100
```

To estimate individual pipeline latencies with one invocation per batch, use
longer runs and keep the same Python/C++ work split.

```bash
python3 "$EXECUTION_DIR/run.py" --state "$EXECUTION_ROOT/state" \
  --output "$EXECUTION_ROOT/rpc" --case python_flat python_grouped \
  --batch-size 1 --warmup-batches 200 --batches 10000
```

Omit both `--suite` and `--case` for the complete matrix. The default is 10
warmup batches and 201 measured batches per worker. `--seed` sets the order
and paired inputs. `--worker` selects the executable, also used to host C++
components for Python. `--timeout` sets a watchdog in seconds for each phase.
The runner stops the worker process group on error and continues with the
remaining cases. Failed runs return a nonzero overall exit status.

## A. Native execution

Each invocation applies one unsigned 64-bit multiply and add. Overflow wraps
modulo 2⁶⁴. The returning value becomes the next input. The RPP and ROS plugins
and the C++ baselines share the same kernel header.

| Case | Work inside one invocation |
| --- | --- |
| `plain` | Call a free function defined in a separate translation unit. |
| `virtual` | Dispatch through a C++ base-class pointer, with the concrete implementation hidden from the loop. |
| `pluginlib` | Call a virtual method on an instance loaded from an exported ROS plugin library. |
| `rpp_direct` | Call a cached native RPP interface without acquiring a slot guard. |
| `rpp_guarded_single` | Resolve the active stage and call it through `with_active_component` in the single-threaded runtime. |
| `rpp_guarded_concurrent` | Repeat with the concurrent runtime and one caller. This measures uncontended access. |
| `ros_intra` | Move a preallocated `UInt64` through one intra-process publication and one callback in a single-threaded executor. The callback computes the result and moves ownership back to the caller. |

The ROS case checks that it received the original allocation. It includes
executor scheduling and may include other internal allocations. Use the
`pluginlib` and virtual baselines to discuss native dispatch overhead.
The ROS result cannot isolate DDS or serialization costs.

## B. Component hierarchy

The suite constructs real RPP scripts containing 1, 5, 10, 50 or 100 native
components. Every node uses the same composite implementation, including
leaves with an empty child list. Each node performs one transform, then calls
its cached children in registration order. Membership remains fixed throughout
measurement. Before warmup, the worker verifies active native instances,
component count, depth and maximum number of children against the matrix.

| Shape | Comparison at the same component count |
| --- | --- |
| `single_1` | One root, no children. |
| `flat_N` | The script calls N independent roots sequentially. |
| `wide_N` | One root calls N−1 children. |
| `binary_N` | A shallow tree with at most two children per component. |
| `deep_N` | Same maximum fanout as binary, with a longer branch capped at 20 levels to limit workspace path lengths. |
| `branched_N` | Same depth as binary, with up to four children per component. |

Depth counts levels below the script. Fanout excludes the script. Each worker
measures script construction, configuration, activation, deactivation, cleanup
and close plus destruction separately. Construction includes reading the saved
configuration and loading plugins. Initial registry preparation, data manager
and builder setup, and process startup are outside those phase timers.
The worker releases cached caller references before deactivation.
The peak resident size covers process startup through measurement. Compare
same-size shapes before attributing memory growth to nesting.

## C. Language boundaries

All pipelines perform five transforms. The calling script invokes each
top-level stage synchronously. An adapted C++ root requires one RPC for a
complete invocation of that root, including its native children.

| Case | Stage layout | RPCs per invocation |
| --- | --- | ---: |
| `cpp_flat` | Five native C++ roots | 0 |
| `cpp_grouped` | C++ → C++ group of three → C++ | 0 |
| `python_native` | Five native Python roots | 0 |
| `python_alternating` | Python → C++ → Python → C++ → Python | 2 |
| `python_flat` | Python → C++ → C++ → C++ → Python | 3 |
| `python_grouped` | Python → C++ group of three → Python | 1 |

The most informative pair is `python_flat` and `python_grouped`. Both do two
Python and three C++ transforms. Grouping also changes the amount of Python
orchestration. The all-C++ pair measures grouping without RPC. The alternating
case changes the work split too. The Python builder places the adapted roots
in a shared C++ host. The worker verifies the adapted slots and the runner
records observed process counts. The host uses RPP's normal component server
and generated adapters with debug logging disabled.

## Read the results

The runner uses a fresh process for each repetition and shuffles each block of
cases with a common input seed. Calls run back to back with no target rate.
Workers validate a single invocation and warmup, then time each batch using
two monotonic clock reads. After measurement the runner independently computes
the expected 64-bit output for every batch. A mismatch, a changed process tree,
or a failing lifecycle call excludes that repetition from the summary.

- `report.md` lists completed and planned repetitions, timings, throughput,
  process counts, memory, CPU and lifecycle phases. Paired comparisons use
  matching repetition numbers only. A ratio above one means the candidate
  took longer than the baseline.
- `summary.json` holds per-run results. `comparisons.json` preserves paired
  differences and ratios. `failures.json` lists failed runs.
- `environment.json` records the machine, CPU affinity, software environment,
  seed and demos revision. `plan.json` records exact cases, seeds and shapes.
  Archive the RPP revisions, compiler options and prepared state with the results.
- Each case directory contains its configuration, command, worker log, ready
  metadata, timing samples with checksums, process-tree CPU and resident memory.
  C++ RPP runs also include `lifecycle.json`. The ROS case records the resolved
  RMW implementation in `ready.json`.

A call is a complete tree traversal or pipeline invocation. Divide by the
number of transforms to obtain the per-stage mean. P50 and p99 summarize
**batch averages**. With `--batch-size 1` they describe individual invocations,
including timer overhead. Timer overhead matters especially for trivial native
calls. Throughput uses the sum of timed batch durations.

CPU sampling uses Linux process ticks between the start and completion
handshakes. Short runs are sensitive to polling and clock granularity. CPU
percentages are suppressed below ten ticks. Increase `--batches` for a longer
measurement window. RSS sums can double-count pages shared by the Python and
C++ processes. These measurements do not establish hard real-time guarantees,
deadline behavior under load or performance on large payloads.
