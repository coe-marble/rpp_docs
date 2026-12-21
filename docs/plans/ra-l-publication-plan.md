# RPP publication plan

Develop two standalone IEEE Robotics and Automation Letters manuscripts. The
first evaluates RPP's component runtime against equivalent ROS 2 mechanisms.
The second evaluates the estimation and control architecture on a marine robot.
Use the Jetski stack as a common application, with component replacement as the
core experiment and delayed sensing as the closed-loop experiment.

## Paper 1 — RPP Core

**Working title** — *Robotics Plugin Platform for Typed Component Composition
and Stateful Reconfiguration in ROS 2*

### Research questions

1. **Composition.** How much application-specific integration changes when a
   nested C++ control component is replaced by a Python component in another
   process? Can the application keep the same call site and activation interface?
2. **Replacement.** With fixed controller math, which state and lifecycle
   guarantees hold when a fresh instance takes over? What are the interruption,
   execution cost, and recovery behavior compared with a matched ROS 2 design?

### Features and prior art

| Feature to highlight | Why it matters | Closest comparison |
| --- | --- | --- |
| **One method and activation contract for direct C++ calls and Python RPC** | A common generated interface may remove caller changes when the language or process boundary changes. | `pluginlib` loads typed C++ implementations. ROS 2 has generated C++/Python interfaces and C++ component containers. OpenRTM already provides language interoperability and managed components through CORBA. The candidate contribution is how RPP combines direct dispatch, generated RPC, and activation under the same component contract. [RPP component runtime](../component_connection.md) · [ROS `pluginlib`](https://index.ros.org/p/pluginlib/) · [ROS 2 composition](https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/nodes/About-Composition.rst) · [OpenRTM architecture](https://openrtm.org/en/doc/aboutopenrtm/rtc_architecture/) |
| **Typed child slots and configured ownership** | A parent declares required, optional, or list slots. The runtime manages candidate instances and external host ownership. Test that changing one child keeps the parent and sibling running. | ROS 2 offers node lifecycle and container membership. `ros2_control` manages controller lifecycles, resource claims, and chained controllers. Rock and MoRC already demonstrate online reconfiguration. [RPP slot lifecycle](../runtime-lifecycle.md#slots-and-dynamic-modification) · [ROS 2 managed nodes](https://design.ros2.org/articles/node_lifecycle.html) · [Controller chaining](https://control.ros.org/lyrical/doc/ros2_control/controller_manager/doc/controller_chaining.html) · [Rock](https://doi.org/10.1007/s10846-020-01234-9) · [MoRC](https://doi.org/10.1109/ICRA57147.2024.10611553) |
| **Application-supplied state on activation, guarded calls, and instance IDs** | A declared state payload can initialize a fresh instance. Guards let the owner stop admitting new work and drain in-flight calls. An instance ID distinguishes stale handles from a replacement under the same name. | The standard ROS 2 `ChangeState` request carries a transition. A ROS application can implement state export/import with a typed service. `ros2_control` switches controllers and its stock PID can retain its integral term when reactivating the same instance. Give the ROS baseline warm transfer to a fresh instance as well. [Typed handover](../runtime-lifecycle.md#typed-handover) · [C++ guard semantics](../cpp-runtime.md#selecting-a-threading-mode) · [ROS `ChangeState`](https://github.com/ros2/rcl_interfaces/blob/lyrical/lifecycle_msgs/srv/ChangeState.srv) · [ROS 2 PID controller](https://control.ros.org/lyrical/doc/ros2_controllers/pid_controller/doc/userdoc.html) |

Use the registry and saved configurations to explain the integration workflow.
The main evidence belongs to the method contract, instance lifecycle, and state
transfer. Developer tooling and borrowed buffers can be supporting examples.

### Experiments

1. **Port one real component across the process boundary.** Use a one-axis
   velocity PI controller under `ControlLaw` with a Jetski surge trace from MORE
   or recorded data. Make it one stage of a small C++ cascade, with an unaffected
   sibling stage. Keep the input trace, gains, limits, and C++ caller fixed. Start
   with C++ in process, then select Python in a component server through the
   saved assignment. Compare the same task starting from a native C++
   `pluginlib` plugin and using a typed rclcpp/rclpy request/reply service for
   the Python implementation. Archive both working versions and their diffs.
   Count hand-written interfaces, conversions, and lifecycle wiring for the
   initial implementation and for the port. Record configuration edits and
   generated files explicitly so the comparison shows where the work moved.
2. **Switch with equivalent initial state.** At a sampled point with nonzero
   integral state, compare an uninterrupted reference, a cold replacement, and
   a warm replacement. Run on a fresh native C++ instance and a fresh Python
   instance. Give the ROS baselines the same PI operations and warm-start data.
   Compare the transferred integral and first output at the same logical step,
   with a declared numerical tolerance. Separately time the gap between the last
   valid old output and first valid new output in continuous 20 Hz operation.
   Record request-to-output time, missed scheduled updates, and output jumps.
   Measure preconfigured targets and report setup time for a newly loaded target
   as a different case. If the manuscript compares controller-manager switching,
   run a matching `ros2_control` switch with the same controller and output
   policy. [ROS 2 controller manager](https://control.ros.org/lyrical/doc/ros2_control/controller_manager/doc/userdoc.html)
3. **Check failure paths and steady-state cost.** Hold a guarded call in flight
   across a switch request and attempt one more call using the outgoing ID. Try
   a mismatched handover schema and a target that fails activation. Trace which
   calls were admitted, when the old instance stops, which instance owns the slot,
   and what the owner must do to recover. The guard drain timeout applies to
   in-flight calls. Measure the callback and total interruption as well. For the
   nominal workload, report per-run median and p99 request-to-output latency,
   start-to-start jitter, missed releases, and CPU per completed operation,
   counting both endpoint processes. Use the native direct-call and mixed-language
   service baselines at the same offered rate and payload. The saved echo matrix
   has cases that favor each system and provides context for overhead.
   [Benchmark methodology](../benchmarks/communication.md)

If the paper claims continuity on Jetski, trace the live control stack as well
as the fixture. The control node pauses the worker and publishes a safe command
on its control interface before preparing handover. Clearing outputs
invalidates feedback before the factory can include it in `previousControl`.
Plugin history can still transfer. Record both the driver-facing command and
the available actuator feedback during the switch.
[Control switch implementation](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/src/ros/control_script_node.cpp#L673) ·
[Output clearing](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/include/rpp_control/detail/control_script_execution.hpp#L319)

**Submission gate.** The same application loop must complete both placements
and demonstrate the contracted state transfer. Show a concrete integration
saving against the matched ROS 2 implementation, along with its timing cost and
recovery behavior. If the result is limited to direct calls beating a topic echo,
hold the core submission. If failures leave a partially changed slot, document
that result and the recovery the application actually performed.

### TCP socket buffer sensitivity — draft results paragraph

We examined whether larger socket buffers improved ROS 2 Fast DDS service
latency relative to RPP RPC over loopback TCP. In a single-run pilot at
30 Hz, increasing both buffer requests from 208 KiB to 4 MiB with
non-blocking sends reduced mean round-trip latency in three of twelve
workloads. For 10 MiB payloads, mean ROS 2 latency increased by 33.2–65.2%
across all four C++ and Python client–server combinations. RPP had lower
mean latency in every workload under all three ROS 2 configurations,
including blocking sends at 4 MiB.

Keep the [19 December pilot results](rpp-tcp-buffer-pilot-2026-12-19.md)
separate from the ten-repetition campaign. The pilot checks whether the
observed ranking changes on this host. It cannot establish an optimal buffer
size or a repeatable slowdown.

## Paper 2 — Localization and control

**Working title** — *Composable Localization and Control for Marine Robots
Under Delayed Sensing*

### Research questions

1. **Delayed sensing.** Under bursts of delayed position fixes, does replay on a
   spare estimator preserve the freshness of the state actually used by the
   controller? What does it cost in correction latency, tracking, CPU, and memory?
2. **Reuse of the control stack.** Can a change in estimation model or sensor
   layout reuse the same reference generator, control law, and actuator mapper?
   Which compatibility checks and projection code are needed in RPP and in an
   idiomatic ROS 2 stack?

### Features and prior art

| Feature to highlight | Why it matters | Closest comparison |
| --- | --- | --- |
| **Live estimator plus spare replay instance** | The worker can keep processing current events while the spare rewinds and catches up. The worker adopts the repaired estimator at a boundary where both have consumed the same event sequence. This can trade spare capacity and correction delay for a more regular live path. | `robot_localization` already rewinds and reprocesses lagged measurements. PX4 EKF2 uses a delayed fusion horizon with an output predictor. GTSAM offers fixed-lag factor-graph smoothing. Use `robot_localization` as the external timing baseline and RPP inline replay to isolate the architecture. [RPP replay design](../interfaces/estimation/generic-estimation-and-localization.md#late-measurement-replay) · [`robot_localization` smoothing](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/doc/state_estimation_nodes.rst) · [PX4 EKF2](https://docs.px4.io/main/en/advanced_config/tuning_the_ecl_ekf#overview) · [GTSAM fixed lag](https://borglab.github.io/gtsam/fixedlagsmoother/) |
| **An estimator/model contract with configured dimensions** | EKF and UKF consume a configured model and measurement layouts. Compare how a new model fits the same estimator runner and control interface. | `robot_localization` supports EKF and UKF with a defined 15-state navigation vector and configurable sensor inputs. RPP's bundled navigation model also uses 15 states. A different state width requires a separate model demonstration. [RPP estimation interfaces](../interfaces/estimation/generic-estimation-and-localization.md#what-the-estimator-and-model-each-do) · [Bundled navigation model](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/plugins/models/navigation_model.hpp#L40) · [`robot_localization` state definition](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/include/robot_localization/filter_common.hpp) |
| **Checked signal layouts from state through allocation** | Configuration matches quantity, frame, resource, and size and prepares gather routes. The control cascade can use a planar projection from different estimators. The allocator maps limited actuator output back to realized control for the next controller tick. Coordinate conversion still requires the appropriate adapter. | A ROS 2 stack can reuse a stable `Odometry` interface, TF conversions, Nav2's controller plugins, and `ros2_control` chainable interfaces with resource claims. Measure where RPP removes projection or binding work and where both stacks change configuration only. [RPP signal routing](../interfaces/shared-bind-and-runtime.md#routes-and-limits) · [RPP control loop](../interfaces/control/control-stack-and-message-map.md#control-loop) · [Nav2 controller server](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/controller_server/) · [Controller chaining](https://control.ros.org/lyrical/doc/ros2_control/controller_manager/doc/controller_chaining.html) |

Lead with the worker/executor architecture and its consequences at the
controller. Use the same path-following cascade and waterjet allocator for the
timing experiment. Parallel dual-rate filtering also has prior art. Compare
RPP's replay and sequence-matched adoption with that family of approaches in
related work. The saved Jackal and AR.Drone bags show agreement with
`robot_localization` alongside higher process CPU and peak RSS. The stock Jetski
profiles have replay disabled.
[Dual-rate filtering](https://elib.dlr.de/91228/1/Computationally%20Distributed%20Real-Time%20Dual%20Rate%20Kalman%20Filter.pdf) ·
[Localization results](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/test/results/report.md) ·
[Jetski localization](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/README.md?plain=1#L76)

### Experiments

1. **Trace the correction to control.** Enable replay and trace one identifiable
   late fix from acquisition and receipt through correction or replay adoption,
   publication, and the control tick that first uses it. Jetski's navigation
   projection suppresses same-stamp corrections by default, and the controller
   rejects repeated state stamps. Confirm whether the correction reaches control
   on a later stamp and how long that takes. Log both the estimate stamp and the
   newest fused acquisition times per sensor. A prediction can advance the
   estimate's timestamp without incorporating newer observations.
   [Navigation projection](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/src/ros/navigation_interface.cpp#L271) ·
   [Control input acceptance](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/src/ros/control_script_node.cpp#L211)
2. **Isolate replay with identical recorded inputs.** Compare the RPP EKF with
   inline and background replay, and `robot_localization` EKF with smoothing
   enabled. Match frames, sensor masks, rates, initialization, covariances,
   and effective history coverage. RPP retains records and `robot_localization`
   configures seconds, so measure what both actually retain at the tested rates.
   Try nominal arrival, an isolated late fix within history, a burst that
   reorders consecutive fixes, and a fix beyond history. A starting synthetic
   sweep is delays of 0.25, 0.75, and 1.25 times the measured history span. Use
   the pilot and field timing data where available to select the final delays.
   Compare the RPP posterior and covariance after catch-up with the same EKF
   given the events in timestamp order under the same prediction/noise policy.
   Record drops and compare worker time, executor callback time, publication
   gaps, catch-up time, process CPU, and peak RSS. If timing is close under the
   nominal workload, use one repeatable load condition representative of the
   target computer. Record the load and keep it matched across arms.
   [Existing localization comparison](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/test/robot_localization_parity/README.md)
3. **Measure the effect in closed loop.** In MORE, run a straight–turn–straight
   path at the Jetski control rate of 20 Hz. Inject the same delay schedule at
   turn entry with timely IMU input. Match initial conditions, sensor models,
   noise seeds, reference, controller, allocator, and actuator limits. Let
   observations follow each simulated trajectory naturally. Project all
   estimators into the same six-value planar control input, preserving estimate
   stamps and frame semantics. Use matched projection and delivery for the
   replay comparison and measure the production projection as a deployment
   check. Report per-run p99 age of the estimate actually consumed by control,
   time to first use of the delayed correction, and stale or missing-state
   ticks. Measure cross-track RMS and peak error against simulator truth,
   command gaps, dropped corrections, and process CPU and memory. Repeat one
   representative maneuver on the vehicle if access permits and report which
   outcomes were observed there. [Jetski simulation](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/README.md?plain=1#L252) ·
   [Jetski control rate](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/launch/control.launch.py#L80)
4. **Demonstrate reuse with a concrete model change.** Keep the control script,
   controller and allocator, and use the same planar projection across the
   existing hardware and simulation sensor configurations. Record the model,
   sensor, and configuration changes and compare with a ROS design that already
   exposes standard `Odometry`. To claim flexibility across model dimensions,
   also run one six-state planar model with position, yaw, and body velocities
   through the existing estimator runner. Record any new model, adapter, or
   control changes. In a deterministic binding check, reorder equivalent source
   fields and verify the same input to control. Submit one wrong declared frame
   and one missing required field and record what the RPP and explicitly
   validated ROS configurations diagnose. [Jetski estimator configurations](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/.rppws/script_descriptions/linked_navigation_estimation.json#L11) ·
   [Control projection requirements](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/src/ros/navigation_interface.cpp#L190)

Background replay runs on the ROS executor and can group several late fixes in
one rewind. Use the isolated-fix case and replay work counters to help interpret
the difference from inline replay. A claim about the benefit of concurrency
alone needs a comparison with equivalent batching. `replay_events_per_tick`
limits queued events per callback. Reprocessing the retained history adds work,
and the executor also publishes estimates. Measure callback wall time and
publication gaps under load before claiming a timing bound.
[Replay service](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/src/ros/estimator_script_node.cpp#L500) ·
[History reprocessing](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/include/rpp_localization/estimation/replay.hpp#L198)

**Submission gate.** Background replay must improve a control-facing metric
over inline replay by a practically meaningful amount. Against
`robot_localization`, show an advantage or a useful trade-off within the
target's accuracy and resource limits. For example, fewer stale-state ticks
may justify higher memory use if tracking stays within its tolerance. If replay
improves estimator timing while controller inputs and behavior show no practical
benefit, narrow the claim to estimation. If the study yields only filter parity,
hold the application submission until there is an independently defensible result.

## Execution order and evidence

| Milestone | Deliverable and completion check |
| --- | --- |
| **Freeze the baselines** | A manifest pins the integration repo, runtime, generator, application libraries, ROS packages and middleware, compiler flags, image, and experiment configuration. Choose the PI fixture and one Jetski maneuver. |
| **Collect two pilot traces** | Show one native-to-mixed-language PI replacement and one late fix reaching the consumer. Use them to check the instruments and choose deadlines, tolerances, a smallest worthwhile effect, and a repeat count before final collection. Jetski's 20 Hz loop provides a 50 ms unit for interpreting control interruptions. [Jetski control rate](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/launch/control.launch.py#L80) |
| **Run paired final comparisons** | Replay the same seeds or recorded inputs across arms, vary run order, and include all failures and timeouts. Report paired effect sizes and their uncertainty across independent runs or maneuvers. Treat estimates too imprecise to distinguish a worthwhile effect as inconclusive. Use ROS time for sensor age and monotonic time for elapsed execution. |
| **Reproduce and draft** | Reproduce each paper's principal result from a pinned, shareable artifact. The core letter gets the component architecture and switch trace. The second gets the sensor-to-actuator architecture and paired delay/trajectory results. Include each paper's own methods, baselines, limits, and results in its six-page draft. Cite and disclose the companion manuscript. [RA-L author instructions](https://www.ieee-ras.org/publications/ra-l/ra-l-information-for-authors/) · [IEEE submission policy](https://journals.ieeeauthorcenter.ieee.org/become-an-ieee-journal-author/publishing-ethics/guidelines-and-policies/submission-and-peer-review-policies/) |

Start the two pilots before writing results sections or expanding the
communication matrix. Draft the core architecture first. Submit each paper
when its own gate is met.
