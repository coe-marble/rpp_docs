# When to choose RPP and how to evaluate it

Evaluate RPP as a tool for assembling robotics applications from reusable,
configured components. The central question is which engineering jobs RPP
makes easier than a conventional ROS 2 design, and whether that benefit pays
for registration, generated interfaces, and operating another runtime.

## The deployment decision

| Situation | Starting choice and rationale |
| --- | --- |
| You repeatedly assemble variants of an application from components your team owns. | Use RPP for the application internals. A saved component carries its parameters, local data, and nested assignments. You can reuse the configured component and choose implementations through the workspace. The destination needs the registered plugin and its dependencies. [RPP workspaces](../workspaces.md#components-are-self-contained-reusable-folders) |
| One application owns the timing and explicitly invokes several interchangeable algorithms. | Consider native RPP if the configuration and lifecycle matter. The application controls call order and can call same-language plugins directly. For a fixed, same-language chain or one ordinary C++ plugin interface, a plain library or `pluginlib` host already covers much of the job. [RPP architecture](../architecture.md) · [ROS `pluginlib`](https://index.ros.org/p/pluginlib/) |
| A controlled application sometimes needs to call a Python implementation from C++ or vice versa. | Consider RPP when the generated synchronous adapter and ownership of the child process remove application-specific plumbing. Use ROS 2 services for a boundary that already has independently deployed ROS components or needs to be part of the ROS graph. Budget and measure time spent waiting on the call. [RPP component connections](../component_connection.md) · [ROS 2 architecture](https://arxiv.org/abs/2211.07752) |
| You need independently deployed sensors, tools, or robots to exchange data, with discovery and delivery policies. | Use ROS 2 for those boundaries. The same choice applies when a standard Nav2, `robot_localization`, or `ros2_control` configuration already covers the job. ROS 2 supports in-process C++ composition, and `ros2_control` already supports chained controllers and claimed interfaces. [ROS 2 composition](https://github.com/ros2/ros2_documentation/blob/rolling/source/ROS-Framework/nodes/About-Composition.rst) · [ROS 2 QoS](https://design.ros2.org/articles/qos.html) · [Controller chaining](https://control.ros.org/lyrical/doc/ros2_control/controller_manager/doc/controller_chaining.html) |
| You want to use the same configured model in an offline workflow and a live ROS node. | Consider RPP when model variants and reuse justify the registry. MORE already loads the vessel configuration through `Simulation`, and its ROS node constructs that same class. A plain shared library and a ROS wrapper are the comparison if the configuration is simple. [MORE simulation](https://github.com/MOREnvironment/more_simulation/blob/a3a7795a9c79fa521b8792b0e211377b1309b2db/more_simulation/simulation.py#L38-L45) · [MORE ROS wrapper](https://github.com/MOREnvironment/more_simulation/blob/a3a7795a9c79fa521b8792b0e211377b1309b2db/more_simulation/simulation_ros.py#L51) |

The Jetski architecture is a concrete hybrid. ROS 2 handles sensors, TF,
Nav2, and the vehicle driver. RPP assembles the estimation and control internals
and exposes the application through ROS interfaces, including `FollowPath`.
[Jetski deployment](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/README.md?plain=1#L44)

## Features to lead with

1. **Reuse a configured component tree.** RPP gives a tuned component with its
   nested assignments a concrete home in `.rppws`. In Jetski, the pose and path
   configurations share eight top-level assignments by slot and saved component
   ID, including the state provider and waterjet allocator. The two cascades
   link to the same configured velocity PID and wrench smoother while selecting
   different outer controllers. This is reuse of configuration across two jobs.
   [Jetski configurations](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/.rppws/script_descriptions/linked_e43328167171.json)
2. **Choose execution and manage components through a common contract.** RPP
   generates Python and C++ interfaces from the plugin schema, dispatches local
   calls directly, and supplies RPC adapters for cross-language calls. Managed
   activation, guarded access, and status let the application control the
   lifetime of what it loads. The registry, workspace GUI, and ROS slot services
   make this a workflow someone can use. Registration and regeneration are part
   of its cost, including coordination when schemas or native dependencies
   change. [Registration and configuration](../workflows.md) ·
   [Runtime lifecycle](../runtime-lifecycle.md) ·
   [Refresh, rebuild, and reload](../registry.md#refresh-rebuild-and-reload)
3. **Connect robotics signals by their declared meaning.** The application
   prepares routes using quantity, frame, resource, and size. Compatible field
   ordering can change, and incompatible layouts or conflicting writers can be
   diagnosed during preparation. The control application publishes the resolved
   layout and bindings for inspection. This is most valuable when producers and
   consumers actually vary. With fixed messages and an existing ROS adapter,
   ROS's shared interface may already give the same reuse. Physical coordinate
   conversions still belong in an explicit adapter. [Field routing](../interfaces/shared-bind-and-runtime.md#routes-and-limits) ·
   [Control layout and status](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/README.md#ros-inputs-and-outputs)

## Publication review

I went through RPP again, including the implementation, the control and localization libraries, your existing benchmark results, and published work on component-based robotics software.

**My honest assessment is that RPP has a credible publication case. I would currently describe it as an architectural innovation with several promising research contributions. I haven't found sufficient evidence to call it revolutionary.**

There is, however, a particularly interesting research opportunity here that goes beyond individual plugin features.

## 1. What the existing research tells us

I found a 2025 paper that is exceptionally relevant to your work.

[Software reconfiguration in robotics — Peldszus et al., Empirical Software Engineering, 2025](https://link.springer.com/article/10.1007/s10664-024-10596-9)

The authors reviewed **78 publications, four robotics frameworks and 48 robotics software systems**. Their findings reveal a gap between research and practice. Researchers have developed sophisticated structural reconfiguration techniques, while practical robotics applications predominantly use parameter reconfiguration.

They also identify difficulties with managing intermediate states, component transitions and the implementation complexity of reconfiguration.

**RPP directly addresses several of these problems.** You have implemented a framework where structural reconfiguration is available to developers of arbitrary plugin types.

That gives you a research motivation grounded in published literature.

## 2. Additional RPP features worth considering

Beyond your original list and my previous additions, these deserve attention.

### A. Recursive composition and interchangeable subsystems

**Publication potential — Very high**

A component implementing a plugin type can itself contain components implementing that same plugin type.

Your cascade controller is a particularly good example.

```text
ControlLaw
 ├── PIDPoseController2D
 ├── RegulatedPurePursuitController2D
 └── CascadeController3
       ├── ControlLaw
       ├── ControlLaw
       └── ControlLaw
```

From the application's perspective, an individual controller and a complete cascade expose the same `ControlLaw` interface.

This means an engineer can change the internal architecture of a subsystem while retaining the surrounding application's interface, provided the declared inputs and outputs remain compatible.

You could distribute a complete configured controller architecture as a reusable component.

[Actual cascade implementation](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/include/rpp_control/cascade_control_law.hpp#L36)

### B. Automatic process placement based on implementation language

**Publication potential — Very high**

Your implementation goes further than simply supporting Python and C++.

The runtime traverses the component hierarchy, identifies language boundaries, groups compatible foreign-language components into shared processes, and delegates construction of their descendants to those processes.

Consider this configuration.

```text
Python application
 │
 ├── Python plugin                 Native
 │
 └── C++ composite plugin         Cap'n Proto RPC
       ├── C++ plugin             Native
       ├── C++ plugin             Native
       └── C++ plugin             Native
```

The communication boundary can surround an entire subsystem. Internal C++ calls remain native.

This enables an interesting development workflow.

- Prototype algorithms in Python.
- Identify computational bottlenecks.
- Replace selected implementations with C++.
- Group tightly coupled algorithms into a native composite.
- Retain the application's plugin contract.

I would experimentally investigate how much of a robotics application can be optimized through this workflow while keeping its orchestration code intact.

[C++ component construction](../../../src/rpp_cpp/src/component_constructor.cpp#L103) · [Python component construction](../../../src/rpp_py/rpp_py/context_builder.py#L468)

### C. Optional functionality within a plugin contract

**Publication potential — Medium-high**

I found something we previously overlooked entirely.

Your schema annotations support optional methods.

```capnp
bindCostmap @3 (reader :Maps.CostmapReader)
    -> (status :UInt8) $Anot.optional;
```

The generated interface provides an unsupported-operation response for implementations that omit this method.

A simple PID controller and a controller requiring environmental information can therefore implement the same base contract.

This is useful for developing extensible robotics interfaces because increasingly sophisticated algorithms can introduce additional requirements without forcing every implementation to provide that functionality.

[ControlLaw contract](../../../src/rpp_interfaces/plugin_types/control/control_law.capnp#L83) · [Schema annotations](../../../src/rpp_common/rpp_common/plugin_types/anot.capnp#L8)

### D. Plugins can exchange callable interfaces

**Publication potential — High**

This deserves more emphasis than I gave it previously.

RPP can pass a typed interface to another plugin, which can retain that interface and invoke its methods later. It can also return callable interfaces.

That enables patterns such as:

- A controller receiving a map provider.
- An optimizer receiving a mathematical model.
- A simulator receiving a sensor model.
- An algorithm receiving a configurable evaluation function.

Cap'n Proto capabilities provide the underlying mechanism for distributed operation.

This is particularly valuable because a component can request information when it needs it through a defined API.

Your current pure-pursuit controller specifically requires a native costmap reader, demonstrating an important practical distinction between general interface capabilities and timing-sensitive execution requirements.

[Capability implementation](../../../src/rpp_cpp/include/rpp_cpp/capability_input.hpp) · [Cross-language capability scenarios](../../../src/rpp_cpp/tests/test_capability_input.cpp#L157) · [Costmap binding](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/plugins/controllers/regulated_pure_pursuit_controller_2d.hpp#L156)

### E. Computable component configuration

**Publication potential — Medium**

RPP parameters can be calculated through Python even for C++ plugins.

This allows developers to:

- Calculate controller gains from vehicle properties.
- Derive matrices from physical parameters.
- Share geometric definitions between components.
- Import calibration data.
- Generate configurations programmatically.
- Perform parameter sweeps through builder overrides.

The resolved parameters are available to the native implementation during configuration.

This is especially attractive for robotics research, where configurations frequently contain derived mathematical quantities.

[Parameter architecture](../workspaces.md#parameters-are-python-definitions)

### F. Runtime parameter changes with explicit state management

**Publication potential — High**

There is more depth here than ordinary runtime parameter setting.

The runtime supports typed parameter validation, read-only declarations, guarded-call draining, plugin acceptance callbacks, and committing accepted parameter changes.

Your localization implementation demonstrates why this matters.

When changing the Mahalanobis gating thresholds, the estimator:

- Retains the current posterior.
- Invalidates obsolete replay history.
- Cancels outstanding replay work.
- Updates both estimator instances.

Your progress monitor provides another example. Changing its movement thresholds starts a new progress window while retaining a previously latched stop decision.

These are examples of **reconfiguration where the component explicitly controls the validity of its internal state**.

[Runtime parameter implementation](../../../src/rpp_cpp/src/slot_manager.cpp#L420) · [Estimator implementation](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/include/rpp_localization/estimation/shared_estimator.hpp#L102) · [Progress monitor](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/plugins/mission_monitors/progress_mission_monitor.hpp#L76)

### G. Selectable synchronization overhead

**Publication potential — High**

Your C++ runtime has two threading policies.

| Feature | Single-threaded | Concurrent |
|---|---|---|
| Lifecycle ownership | One thread | One thread |
| Concurrent guarded calls | No | Yes |
| Slot mutexes | No | Yes |
| Guarded-call draining | Local checks | Concurrent tracking |
| Dynamic components | Supported | Supported |

This is a good engineering decision. An application can select the synchronization mechanisms appropriate to its execution model.

It also creates a meaningful performance research question.

**What is the computational cost of adding runtime reconfigurability to a high-frequency robotics application?**

[Threading implementation](../../../src/rpp_cpp/include/rpp_cpp/threading.hpp#L50)

### H. Deferred component self-deactivation

**Publication potential — Medium**

A plugin can request its own deactivation while executing.

The application processes that request at an appropriate lifecycle boundary. Multiple requests can be consolidated, and failed requests can remain pending for retry.

This provides a mechanism for implementing component-driven fault reporting and controlled degradation.

[Self-deactivation mechanism](../runtime-lifecycle.md#access-identity-and-guarded-calls)

### I. Memory management expressed through interface definitions

**Publication potential — Medium-high**

Your interface language already includes several interesting annotations.

| Annotation | Purpose |
|---|---|
| `$Anot.plugin` | Declare a discoverable plugin contract |
| `$Anot.lifecycleState` | Declare typed activation state |
| `$Anot.optional` | Declare optional operations |
| `$Anot.hintSize` | Provide initial allocation hints |
| `$Anot.allowBorrowedData` | Allow externally owned native buffers |
| `$Rt.realtime` | Identify timing-sensitive methods |

The combination is interesting because interface definitions describe aspects of execution, memory ownership and lifecycle in addition to the data being exchanged.

The allocation hints influence initial allocation, while the real-time annotation currently expresses intent. A hard real-time guarantee would require additional enforcement and evidence.

[Core annotations](../../../src/rpp_common/rpp_common/plugin_types/anot.capnp) · [Execution annotations](../../../src/rpp_interfaces/plugin_types/common/execution.capnp)

### J. Configuration validation before changing a running system

**Publication potential — Very high**

I found a particularly interesting implementation in `rpp_control`.

Before switching controllers, the application can construct a preview of the proposed component selection and evaluate its routes and actuator limits.

The application can therefore detect incompatible proposed configurations before committing lifecycle changes.

This is a stronger research direction than ordinary plugin loading.

[Switch route validation](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/include/rpp_control/detail/control_script_configuration.hpp#L105)

---

## 3. How revolutionary are these features?

I would be careful about limiting your literature comparison to ROS 2. There are several frameworks a knowledgeable reviewer could bring up.

| Feature | Existing related work | RPP's opportunity |
|---|---|---|
| Custom plugin types | ROS `pluginlib` | Generated multilingual contracts with lifecycle and management |
| Runtime controller switching | `ros2_control` | Generalization to arbitrary plugin types |
| Component-oriented programming | Orocos RTT | Integration of native execution and generated adapters |
| Language-independent interfaces | OpenRTM-aist | Automatic process construction from configured component trees |
| Hierarchical composition | Rock and Syskit | Reusable configured plugin subtrees |
| Stateful component switching | Ulbrich et al., 2012 | Generated handover contracts across custom plugin types |
| Online controller reconfiguration | Wirkus et al., 2020 | Integration with application-defined validation and configuration |
| Zero-copy data access | Cap'n Proto and ROS 2 intra-process communication | Explicit native borrowing and ownership in generated interfaces |

Relevant prior work includes [Orocos RTT](https://docs.orocos.org/rtt/orocos-task-context.html), [OpenRTM-aist](https://openrtm.org/en/doc/aboutopenrtm/rtmiddleware/), [Rock compositions](https://www.rock-robotics.org/documentation/system/compositions.html), [Ulbrich et al.](https://sys-sideshow.cs.tu-dortmund.de/publications/ulbrich_12_rose.pdf), and [Wirkus et al.](https://link.springer.com/article/10.1007/s10846-020-01234-9).

Individual mechanisms have substantial precedent. **The integration of these mechanisms into a general-purpose plugin development workflow is where I see RPP's strongest contribution.**

## 4. What your existing performance results actually show

I reviewed your saved benchmark results again. There are interesting findings already.

| Scenario | RPP mean RTT | ROS 2 reliable mean RTT |
|---|---:|---:|
| C++ native, 64 B | **0.19 µs** | 11.32 µs |
| Python → C++, 64 B | 210.12 µs | **195.88 µs** |
| C++ → Python, 10 MiB | **9.20 ms** | 25.51 ms |
| Python → C++, 10 MiB | 26.97 ms | **22.96 ms** |

These figures come from the archived `full-results/report.md` in the original ROS workspace. The generated report is local to that run. See the [communication benchmark guide](../benchmarks/communication.md) for the current protocol.

The directional asymmetry is particularly interesting. The implementation language of the caller matters considerably.

**I also found a significant benchmarking issue.**

Your C++ RPP benchmark reuses the previously allocated packet, while your ROS 2 implementation creates a copy for each publication through:

```cpp
publisher->publish(std::make_unique<Packet>(packet));
```

That copy is included in the measured workload. The native RPP endpoint simply returns its input reader.

Consequently, the current measurements include differences in memory allocation and copying, method dispatch and executor scheduling. Attributing the entire difference to DDS would be technically indefensible.

[Archived RPP exchange](https://github.com/coe-marble/rpp_demos/blob/36bb98ea2e040bbe86d4b6da4e8aa8e0b3bc33cb/benchmarks/communication/cpp/rpp_worker.cpp#L94) · [Archived ROS publication](https://github.com/coe-marble/rpp_demos/blob/36bb98ea2e040bbe86d4b6da4e8aa8e0b3bc33cb/benchmarks/communication/cpp/ros_worker.cpp#L72)

I would add these baselines before publication:

- Plain C++ virtual function call.
- ROS `pluginlib` loaded implementation.
- Native RPP direct call.
- Native RPP guarded call in both threading modes.
- ROS 2 intra-process communication with equivalent buffer reuse.
- Raw Cap'n Proto RPC.
- RPP-generated Cap'n Proto RPC.

That would isolate the overhead introduced by RPP itself.

## 5. The most important weakness I found

Your current control implementation has a limitation that affects the hot-swapping story.

When a lifecycle operation starts, `begin_slot_operation()` pauses the worker, clears its outputs and publishes the configured safe command.

`clear_outputs()` also resets the realized-control values and invalidates their feedback flags.

The default handover factory subsequently checks `has_previous_control()` before including previous realized control in the activation payload.

This means that, through the default ROS switching path, the previous realized-control feedback appears to be invalidated before the handover is prepared. Controller auxiliary history can still be transferred.

Additionally, a failed target activation can leave the outgoing controller stopped, requiring explicit recovery.

[Operation initiation](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/src/ros/control_script_node.cpp#L673) · [Output clearing](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/include/rpp_control/detail/control_script_execution.hpp#L319) · [Handover preparation](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/src/ros/control_script_node.cpp#L523-L544) · [Failure recovery scenario](../../../src/rpp_cpp/tests/test_component_runtime_scenarios.cpp#L430)

You can already claim managed runtime replacement. Claims of uninterrupted, atomic or bumpless replacement need further development and experimental verification.

## 6. What I would publish

### Paper 1 — RPP core framework

**Proposed title**

*RPP: A Language-Independent Plugin Framework for Composable and Runtime-Reconfigurable Robotics Software*

I would organize the contribution around four features.

| Priority | Contribution | Importance |
|---|---|---|
| 1 | User-defined, language-independent plugin contracts with generated lifecycle and communication support | Fundamental programming model |
| 2 | Recursive composition and reusable configured subsystems | Changes how robotics applications are assembled |
| 3 | Automatic native and cross-language execution | Enables incremental optimization and implementation replacement |
| 4 | Runtime reconfiguration with typed handover, validation and guarded access | Addresses a documented robotics software engineering problem |

The GUI, CLI, registry, parameter management and ROS integration demonstrate the completeness and practical usability of the tool.

**The central research question I would investigate is:**

> To what extent can a robotics framework support interchangeable, hierarchically composed and runtime-reconfigurable algorithms across programming languages while retaining the execution efficiency of native implementations?

### Paper 2 — Localization and control architecture

There is sufficient material for a separate investigation here.

I would focus on:

- Semantic compatibility of numerical interfaces.
- Preparation of data routes before execution.
- Configurable composition of models, estimators and controllers.
- State preservation across compatible reconfigurations.
- Memory allocation and execution-time predictability.
- Separation of numerical execution from ROS communication.

Your existing localization results are encouraging. Across four recorded EKF/UKF comparisons, the numerical worker reports zero allocation calls and position RMS differences from `robot_localization` between 0.1 and 7.1 mm. However, the complete RPP process consumes approximately 9–17% more CPU time in those comparisons.

[Localization results](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/test/results/report.md#results)

That is already useful empirical material, although agreement between two estimators establishes a different property from accuracy against ground truth.

## 7. What could elevate RPP into something genuinely exceptional?

I see one particularly promising direction.

**Make runtime structural reconfiguration a first-class, verifiable operation for arbitrary user-defined robotics plugins.**

Imagine a developer defining a new plugin contract, with RPP providing automatic support for:

1. Discovering compatible implementations.
2. Constructing a candidate component independently.
3. Validating its compatibility with the running application.
4. Preparing typed state transfer.
5. Establishing an execution boundary for replacement.
6. Activating and verifying the replacement.
7. Recovering the previous configuration if replacement fails.
8. Reporting the interruption duration and resulting component state.

You already have substantial parts of this implemented. The missing pieces are comprehensive replacement semantics, recovery, and experimentally demonstrated timing guarantees.

This would also give your AI-assisted component development idea a much stronger foundation. An automated developer could generate a new implementation, register it, evaluate its compatibility and request deployment using a well-defined runtime protocol.

## My final assessment

| Aspect | Assessment |
|---|---|
| Engineering sophistication | Very high |
| Practical robotics relevance | High |
| Individual feature novelty | Low to moderate |
| Combined architectural novelty | Promising |
| Existing experimental evidence | Partial |
| RA-L potential | Credible, with stronger evaluation |
| Revolutionary today | No |
| Potential for a distinctive research contribution | High |

RA-L explicitly welcomes innovative research ideas and significant application case studies. A framework paper can satisfy those requirements if its architectural contribution and engineering benefits are demonstrated convincingly. [RA-L author guidance](https://www.ieee-ras.org/publications/ra-l/ra-l-information-for-authors/)

**I would stop adding unrelated features for the purpose of publication.** RPP already has considerable functionality. I would invest in making its existing composition, language interoperability and reconfiguration mechanisms demonstrably superior for specific robotics development tasks.

The assessment above is based on source inspection, published literature and your existing recorded results. I did not build the workspace or run tests.

---

## Follow-up comment

I would start with the [C++ progress monitor](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/plugins/mission_monitors/progress_mission_monitor.hpp)
and implement a Python version of the same [mission monitor contract](../../../src/rpp_interfaces/plugin_types/mission/mission_monitor.capnp).
Keep the caller fixed and replay the same progress, timeout, and reset events.
Show the application changes required, whether both versions make the same
decisions, and how long the caller waits. That gives the core paper a concrete
example of when a robotics team would choose RPP.

## Evaluation plan

### Core tool paper

**Question.** When does the RPP workflow reduce the work of configuring and
reusing a real robotics component compared with the closest ROS 2 approach?

1. **Reproduce and change the existing Jetski configurations.** From a pinned
   checkout and clean registry, register the libraries, load pose control, then
   configure path following using the existing components. Produce a dependency
   and configuration diff showing what was reused and what had to be changed.
   Compare the same change against the closest existing ROS design. Start by
   assessing the workspace's `labust_control` cascade and the retained Nav2
   controller path for feature equivalence. Use standard plugin selection,
   launch files, parameters, and controller chaining wherever they fit. Count
   initial setup, reused configurations, handwritten adapters and changes to
   application code, and repeated work when adding a variant. Include registry
   creation, regeneration, and version requirements in the RPP cost.
   [LABUST cascade](https://github.com/labust/labust_control/blob/6efbbec8177510f8ec0fadddb90750db6586e33e/README.md) ·
   [Jetski Nav2 configuration and action routing](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/README.md?plain=1#L190)
2. **Reproduce the existing offline and ROS MORE workflows with the same vessel.**
   Load the saved `Jet` vessel configuration through the Python `Simulation`
   API and its ROS wrapper. Verify the selected model, parameters, and response
   to a matched input trace. Then select `Jet_FRD_Coriolis`. Compare the work
   with an ordinary reusable model library and a ROS wrapper. Show which edits
   are one-time setup and which recur for each model variant. If both approaches
   reuse the same configured model with similar effort, publish that boundary
   on when RPP adds value.
   [Saved MORE configurations](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/.rppws/script_descriptions/linked_6a5783b9db46.json)
3. **Use runtime timing to qualify the decision.** Reuse the saved communication
   matrix for direct C++ and mixed-language costs. The 64-byte C++ result is
   0.19 versus 11.32 microseconds for native RPP versus ROS 2 intra-process
   messaging. Across two C++ processes it is 60.31 versus 61.84 microseconds.
   The reliable ROS 2 path wins the 10 MiB Python-to-C++ case in both mean
   latency and completed exchanges. These measurements justify evaluating the
   two placements on their own terms. For any speed claim against same-process
   plugin composition, measure a direct `pluginlib` call with the same work.
   Pin revisions, record the RMW and placement, and report tail latency,
   delivered work, and CPU together. In the archived `full-results/report.md`,
   the native, C++ subprocess and mixed-language tables start on lines 11,
   469 and 3693, respectively.
   [Benchmark scope](../benchmarks/communication.md)

The result to look for is a representative change for which the RPP workflow
reuses an existing configured subsystem with less application-specific work,
while execution still meets the host application's timing needs. A software
tool paper can make that contribution with a reproducible case study and a
careful baseline. [RA-L author guidance](https://www.ieee-ras.org/publications/ra-l/ra-l-information-for-authors/) ·
[Example RA-L tool paper](https://doi.org/10.1109/LRA.2022.3174346)

### Localization and control paper

**Question.** What does the shared estimation and control architecture let an
operator reuse when moving between simulator and vehicle, between the existing
sensor profiles, or between pose and path control?

1. **Document what the deployed stack reuses.** Use the existing Jetski
   hardware, simulation, and sensor configurations. Follow one state estimate
   through the planar state projection, the reference generator and cascade,
   and the waterjet allocator. Show which configurations and algorithms are
   shared. Exercise a compatible layout change and one incompatible declared
   frame at the binding boundary. Compare with a standard `Odometry` input and
   explicit validation in an equivalent ROS 2 pipeline.
   [Jetski localization profiles](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/README.md?plain=1#L76) ·
   [RPP control execution](../interfaces/control/control-stack-and-message-map.md)
2. **Verify that reuse preserves useful robot behavior.** Use the existing
   simulator and available representative bags. For localization, compare
   against the saved `robot_localization` baseline using the same measurements,
   frames, and output rate. For control, test the existing pose and path tasks
   with simulator ground truth and record tracking error, actuator limits, tick
   timing, and finished or aborted missions. Compare against Nav2 or the existing
   control path only when the goal, controller behavior, and hardware limits are
   matched. Jetski's costmap mode selects a costmap host. Verify action routing
   to the Nav2 controller and align tuning for a controller comparison. The
   saved localization data show close agreement and higher process CPU for RPP
   in all four reported cases. Any claim of lower CPU needs new evidence.
   [Jetski action routing](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/launch/navigation.launch.py#L65) ·
   [Localization results](https://github.com/coe-marble/rpp_localization/blob/b16b8cc08f44c5be76d46e197ee739d7ef6d0656/test/results/report.md) ·
   [Jetski simulation](https://github.com/coe-marble/jetski/blob/00c3202e7bd40c76ad3c7f8547ff2d7b04c2ce3e/README.md?plain=1#L252) ·
   [Existing control metrics](https://github.com/coe-marble/rpp_control/blob/a46adacad0249533d278248c12d3196d89cbfc02/README.md#runtime-benchmarks)

The second paper needs an independent system-level result, such as demonstrable
reuse across deployments with quantified correctness and timing trade-offs.
Use the Jetski installation as the core paper's case study if it supplies only
context for the component workflow.

## First milestone

Create the before-and-after configuration and dependency record for Jetski pose
and path control, then verify the same saved vessel configuration in the two
MORE entry points. These tasks expose the strongest adoption claims before
investing in a larger benchmark. Publish the exact configuration, versions,
changed artifacts, and run evidence so another team can check the decision.
