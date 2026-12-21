# RPP benchmark investigation — 18 December 2026

The measurements in this report come from the 17 December campaign, before the recovery changes. The [offline appendix](#offline-appendix) includes the data for independent analysis.

## 1. External host crash — fix implemented

I changed the RPP core, generated C++ adapters and replacement benchmark.

The new recovery sequence is designed to:

1. Handle a disconnected RPC as a failed invocation.
2. Attempt normal component deactivation.
3. Confirm that the external process has actually exited.
4. Release the failed component and its RPC resources.
5. Activate the prepared native fallback with the previously captured state.

A connection failure alone cannot authorize a second active controller.

I also updated benchmark setup to regenerate outdated adapters while preserving existing results.

**Verification remains outstanding.** I added regression tests and checked the changes for whitespace errors. Following your instructions, I did not build or run tests. The original logs contain no stack trace, so the precise cause of `SIGABRT` remains unconfirmed.

## 2. Python → C++ performance — investigated

I found something interesting. The largest additional CPU cost is on the **C++ receiver**.

For 10 MiB messages at 30 Hz, D5 produced these measurements.

| Metric | RPP | ROS 2 service |
|---|---:|---:|
| Mean round trip | 35.21 ms | 30.70 ms |
| Python sender CPU per exchange | 19.05 ms | 14.13 ms |
| C++ receiver CPU per exchange | 28.83 ms | 17.08 ms |
| RPP borrowed-view round trip | 35.16 ms | — |

The RPP receiver consumed more CPU in all ten repetitions.

I identified three relevant implementation details.

- The generated RPP C++ server copies the returned packet into the Cap'n Proto response.
- The ROS 2 service moves ownership of the received payload into its response using `std::move`.
- The installed pycapnp implementation explicitly copies outgoing message segments into Python bytes before passing them to asyncio.

The borrowed-view optimization only addresses reading the final response.

**My recommendation:** Investigate response allocation and copying inside the generated C++ server first. We should also benchmark an explicitly copying ROS 2 responder alongside the current optimized implementation to isolate that difference.

## 3. C++ → Python replacement delay — investigated

I isolated almost the entire delay to Python activation.

| Phase | No load | 50% load |
|---|---:|---:|
| Capture controller state | 0.007 ms | 0.007 ms |
| Deactivate C++ | 0.080 ms | 0.070 ms |
| Activate Python | 31.326 ms | 30.125 ms |
| Total operation | 31.462 ms | 30.252 ms |

I found a particularly suspicious implementation detail in [capnp_schema.py](../../../src/rpp_py/rpp_py/capnp_schema.py#L51).

During the first stateful activation, Python resolves the handover schema. The [schema loader](../../../src/rpp_plugin_registrator/rpp_plugin_registrator/plugin_descriptors/capnp.py#L328) can launch a separate `capnp compile` subprocess to validate it.

This happens during the time-critical activation path.

Under load, the measurements split into two distinct groups.

| Replacements | Median activation | Missed commands |
|---|---:|---:|
| 15 | 7.12 ms | 0 |
| 35 | 30.46 ms | 35 |

Approximately 25 ms remained before the next scheduled command.

**My recommendation:** Resolve and cache lifecycle schemas during component preparation. Then measure activation again. The existing measurements establish where the delay occurs, although they cannot establish exactly how much the schema lookup contributes.

## What I would do next

After rebuilding the updated RPP workspace, verify the host-loss fix from the benchmarks directory.

```bash
./replacement/run_all.sh --from faults \
    --repeats 1 --cooldown 0 --block-cooldown 0
```

I would then prioritize the Python activation optimization. It has a clearly identified time-critical phase and could potentially eliminate the missed commands observed during cross-language replacement.

I deliberately left the two performance optimizations unchanged pending that investigation's next experimental step.

---

## Offline appendix

The two CSV blocks below contain the measurements used for sections 2 and 3. Each can be copied into a spreadsheet or saved as a UTF-8 CSV file. Source links above assume a matching RPP development checkout. The measurements can be analyzed with this document alone.

### Campaign and limits

- The original campaign folder was `~/.cache/rpp-benchmarks/results (5)`. It resumed at D2 on 17 December 2026.
- Both endpoints ran on one Intel Core i7-10750H machine using ROS 2 Lyrical, Fast DDS, Python 3.14.4 and pycapnp 2.3.0.
- The recorded `rpp_demos` revision was `941390e97255baf2af1cac9edd8eae9fcc0052c0`. The workspace included local changes. The revision alone cannot reproduce those changes.
- The source edits from 18 December still need runtime verification. None of the following measurements evaluate the updated code.

### Host loss before the change

The Python component deliberately recorded its PID and exited with status 73 during an RPC. The separate C++ worker also aborted. The runner recorded exit code −6, which indicates SIGABRT on Linux.

| Extra load per control thread | Trials | Python exit markers | C++ worker aborts | Completed cycle records | Shutdown records |
|---|---:|---:|---:|---:|---:|
| 0% | 10 | 10 | 10 | 0 | 0 |
| 50% | 10 | 10 | 10 | 0 | 0 |

No recovery time can be inferred from these trials. On a rerun, inspect the failed RPC, the stop and unload results, exclusive ownership by the prepared native fallback, the first valid command, sibling progress and successful shutdown. The updated unload path allows up to 50 ms for the operating system to confirm child exit after a failed remote stop or cleanup.

### D5 per-run communication data

The Python client issued synchronous exchanges with one outstanding request at a time, using a 10 MiB payload each way and reused application buffers. Each 10-second run scheduled 300 exchanges. The two RPP variants differ in how the client reads the response payload.

For each method, weight the per-run mean round-trip time by completed exchanges. For CPU milliseconds per completed exchange, multiply the sum of endpoint CPU seconds by 1,000 and divide by the total number of completed exchanges. CPU time on the two processes can overlap. Use repeat numbers to compare methods within the same randomized repetition block.

RPP with byte access had a slower mean round trip than the ROS 2 service in 5 of 10 matched repetitions. Its C++ responder used more CPU per completed exchange in 10 of 10. The aggregate latency difference alone does not establish a consistent latency disadvantage in each run.

<details>
<summary>30 communication measurements from communication/D5-python</summary>

```csv
repeat,method,completed,scheduled,mean_round_trip_ms,sender_cpu_s,receiver_cpu_s
1,ros2_service,300,300,27.784409,5.07,3.75
1,rpp_bytes,186,300,50.047907,6.65,5.7
1,rpp_view,263,300,29.084232,3.61,6.97
2,ros2_service,298,300,27.109194,4.8,3.41
2,rpp_bytes,246,300,34.099187,4.04,7.44
2,rpp_view,267,300,26.757921,3.28,6.64
3,ros2_service,297,300,23.794984,4.53,3.32
3,rpp_bytes,191,300,48.326459,6.53,5.69
3,rpp_view,197,300,46.533718,6.43,5.83
4,ros2_service,297,300,27.849177,5.52,3.94
4,rpp_bytes,259,300,29.239978,3.8,6.6
4,rpp_view,200,300,45.196189,6.28,5.77
5,ros2_service,252,300,34.873455,3.25,5.56
5,rpp_bytes,248,300,34.581772,4.21,7.58
5,rpp_view,249,300,33.503146,3.89,7.68
6,ros2_service,260,300,33.042083,3.26,5.6
6,rpp_bytes,251,300,32.695948,4.06,7.1
6,rpp_view,257,300,31.140392,3.77,7.35
7,ros2_service,261,300,34.575322,3.12,5.39
7,rpp_bytes,261,300,27.101592,3.44,6.17
7,rpp_view,214,300,39.578703,5.95,5.36
8,ros2_service,267,300,33.114001,2.96,5.05
8,rpp_bytes,237,300,38.497073,4.5,8.03
8,rpp_view,254,300,32.142792,3.71,7.59
9,ros2_service,268,300,31.70819,3.12,5.36
9,rpp_bytes,256,300,29.853045,3.75,6.75
9,rpp_view,208,300,42.515381,6.34,5.46
10,ros2_service,251,300,35.752117,3.23,5.61
10,rpp_bytes,242,300,35.445177,4.29,7.46
10,rpp_view,252,300,32.541142,3.75,7.66
```

</details>

### C++ → Python per-switch data

The simulated controller ran at 20 Hz with a 50 ms period. At 50% load, each control thread spent an additional 25 ms of CPU time per guarded call. Each load level had ten independent worker processes, with five switches per worker. Use workers as the independent units for uncertainty estimates.

The candidate was already loaded and configured. The operation ran from the switch request through the activation decision. The remaining budget is the time between that request and the next scheduled release. The output gap is the interval from the last valid source command to the first valid command after resumption. It includes a normal command period.

Divide nanoseconds by 1,000,000 to obtain milliseconds. Compute medians separately for each phase and load. A value of 1 in `state_preserved` means the fixture recovered the expected controller integral. All 100 switches preserved it. Under load, 35 of 50 switches missed one command each.

<details>
<summary>100 switch measurements from replacement/nominal</summary>

```csv
load_percent,repeat,cycle,capture_ns,stop_source_ns,activate_candidate_ns,operation_ns,remaining_budget_ns,output_gap_ns,missed_commands,state_preserved
0,1,1,3599,84323,6691590,6800479,49826290,50458231,0,1
0,1,2,8005,80860,32006217,32122771,49750737,51660726,0,1
0,1,3,6775,73530,30208764,30330105,49826081,51224841,0,1
0,1,4,1637,39160,7033914,7085565,49707157,50249139,0,1
0,1,5,1485,21299,6969069,6997866,49845384,50472337,0,1
0,2,1,7639,92298,33647577,33797998,49809313,51489373,0,1
0,2,2,1346,21010,6750930,6780799,49755801,50248569,0,1
0,2,3,9774,79380,32685648,32820302,49856525,51516876,0,1
0,2,4,8241,76984,33132131,33256827,49825543,51463445,0,1
0,2,5,1471,25083,6828587,6868424,49885945,50436312,0,1
0,3,1,4304,83594,30203418,30338702,49873318,50502681,0,1
0,3,2,7199,76543,32380952,32493103,49815861,51542164,0,1
0,3,3,1549,22889,6807941,6842067,49890274,50544784,0,1
0,3,4,6739,73157,30061205,30178335,49722652,51474553,0,1
0,3,5,7711,78433,30649254,30762590,49808036,51571267,0,1
0,4,1,5759,91679,33214880,33368234,49855102,51526848,0,1
0,4,2,4276,75736,33810356,33918319,49852991,51526393,0,1
0,4,3,1694,27222,8315172,8356595,49781831,50873051,0,1
0,4,4,6855,80023,29828564,29957167,49808775,51353221,0,1
0,4,5,7262,83838,31840864,31972131,49804831,51214977,0,1
0,5,1,6611,97241,30476583,30625701,49811775,51534818,0,1
0,5,2,3120,80937,31533754,31645879,49833026,51593825,0,1
0,5,3,5654,72417,30212076,30330990,49810816,51613018,0,1
0,5,4,7861,84733,31093347,31257978,49739614,51553043,0,1
0,5,5,8796,105891,32356073,32503940,49810361,51713648,0,1
0,6,1,8225,91203,34479077,34631092,49867399,50335849,0,1
0,6,2,1540,22073,6623431,6655003,49840680,50548500,0,1
0,6,3,7643,108629,31117520,31278222,49783579,50635830,0,1
0,6,4,3402,76473,28837714,28957685,49794714,50634877,0,1
0,6,5,7704,73638,31642505,31749652,49818491,51393395,0,1
0,7,1,8657,93256,33236891,33390765,49805026,51562787,0,1
0,7,2,3400,112624,32949475,33094316,49765901,51584913,0,1
0,7,3,8610,92225,33444361,33600562,49784889,51469005,0,1
0,7,4,7215,80241,32591233,32718782,49773138,51501153,0,1
0,7,5,6656,82112,34913273,35030497,49789073,51491940,0,1
0,8,1,1490,25814,6870581,6909674,49901106,50302887,0,1
0,8,2,7360,96568,32515816,32650066,49714722,51469722,0,1
0,8,3,8171,72122,30696598,30817625,49810664,51178105,0,1
0,8,4,7939,80904,33022133,33151138,49822136,50485422,0,1
0,8,5,1790,23487,7089321,7121789,49893862,50521781,0,1
0,9,1,3129,92000,33180437,33326213,49755892,51444819,0,1
0,9,2,7074,81435,30318977,30433811,49788763,51421862,0,1
0,9,3,7374,84046,31716542,31850459,49814758,51586701,0,1
0,9,4,9543,78995,32693130,32832103,49835430,51345210,0,1
0,9,5,1405,21907,7114156,7146443,49881297,50636057,0,1
0,10,1,7821,86867,33212101,33356324,49755441,51598981,0,1
0,10,2,6616,76291,33354677,33468608,49838072,51476509,0,1
0,10,3,1074,55057,6971017,7056433,49893260,50390444,0,1
0,10,4,7562,85151,33937740,34073388,49794181,51624357,0,1
0,10,5,8228,76954,30100301,30228273,49769157,51367550,0,1
50,1,1,9817,79450,30061132,30191974,24732807,101285067,1,1
50,1,2,6774,73670,29907957,30026128,24688171,100328954,1,1
50,1,3,1814,25807,7984665,8025375,24841199,50763814,0,1
50,1,4,6878,73083,30461058,30584010,24829141,101495899,1,1
50,1,5,7032,81981,31024771,31148132,24681227,101415476,1,1
50,2,1,3275,23453,6876952,6915998,24813398,50424784,0,1
50,2,2,7185,69628,31084488,31187133,24817626,101473238,1,1
50,2,3,8854,127133,30600805,30778004,24746940,101417854,1,1
50,2,4,8740,75793,30572101,30721240,24745037,101397234,1,1
50,2,5,6681,64005,30351147,30446758,24717312,101341841,1,1
50,3,1,7565,78985,30467193,30597774,24806373,101348278,1,1
50,3,2,1334,20668,6740471,6769740,24899379,50604775,0,1
50,3,3,8895,72671,31618560,31741584,24811370,101375680,1,1
50,3,4,1680,24624,7114139,7152019,24892872,50407925,0,1
50,3,5,9332,65940,29646507,29762224,24787982,101473794,1,1
50,4,1,1933,29646,8181686,8227516,24883247,50908618,0,1
50,4,2,1478,22627,6607708,6639161,24691645,50242246,0,1
50,4,3,6792,70429,29941789,30055642,24826460,101441679,1,1
50,4,4,7541,83393,30682374,30802723,24806780,101435568,1,1
50,4,5,7039,69629,29976434,30093058,24705796,101273977,1,1
50,5,1,6875,77020,30548981,30676769,24805689,101439831,1,1
50,5,2,6753,68199,31067410,31168387,24682944,101482256,1,1
50,5,3,7020,69497,28504506,28618122,24582472,100375970,1,1
50,5,4,6787,68723,30920448,31031643,24804004,101492889,1,1
50,5,5,7534,68855,30816460,30930385,24791759,101224174,1,1
50,6,1,6859,80354,30152099,30282294,24697063,101437288,1,1
50,6,2,9765,68693,30220241,30364963,24745174,101282654,1,1
50,6,3,6987,72292,30313290,30433525,24789132,101496427,1,1
50,6,4,7928,82291,30262988,30386418,24785108,101423389,1,1
50,6,5,7417,89745,30306354,30448497,24753180,101408043,1,1
50,7,1,5240,67646,22401946,22506007,24739877,51394936,0,1
50,7,2,9739,69407,30676096,30781796,24535389,101406661,1,1
50,7,3,7025,75104,29697118,29818508,24789609,101272525,1,1
50,7,4,6708,73553,30096934,30220813,24809602,101366549,1,1
50,7,5,2049,27028,9006866,9050445,24908516,50912668,0,1
50,8,1,4242,30388,7046793,7095114,24606638,50342611,0,1
50,8,2,7647,75282,30247527,30359678,24696580,101475271,1,1
50,8,3,6849,78314,31005085,31126377,24774378,101334296,1,1
50,8,4,7002,72536,30830066,30948792,24782640,101486234,1,1
50,8,5,1071,22997,7119126,7155686,24889092,51337582,0,1
50,9,1,7122,81750,30058198,30189153,24748885,101264738,1,1
50,9,2,1516,21974,6741875,6775641,24814476,50374167,0,1
50,9,3,1896,19517,7201271,7235285,24694821,50319471,0,1
50,9,4,6758,69784,32105950,32221367,24816596,101488001,1,1
50,9,5,4064,40387,7391952,7448531,24882025,50475198,0,1
50,10,1,1495,28557,6580052,6623561,24892502,50301963,0,1
50,10,2,7430,70987,29622711,29726642,24590663,101385744,1,1
50,10,3,1421,34936,7191261,7236781,24858628,50679421,0,1
50,10,4,9082,90140,31222820,31363093,24772187,101447145,1,1
50,10,5,9193,67349,30872653,30986412,24809947,101322722,1,1
```

</details>
