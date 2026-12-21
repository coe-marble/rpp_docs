# TCP socket buffer sensitivity — 19 December 2026

Supporting evidence for [Paper 1 — RPP Core](ra-l-publication-plan.md#paper-1--rpp-core).

**Finding.** Larger Fast DDS socket buffers did not close the latency gap
with RPP in this pilot. At 10 MiB, the 208 KiB non-blocking profile had
the lowest mean latency of the three ROS 2 profiles for every language pair.
At smaller payloads, the preferred profile varied.

## What changed

The main campaign requested 4 MiB send and receive buffers under a Linux
ceiling of 208 KiB. It recorded the requests and host limits only. For this
pilot, both host limits were 4 MiB. We explicitly requested 208 KiB to model
the earlier ceiling and checked the live sockets after warmup. This gives
an approximation of the original condition.

We compared one standard RPP RPC control and three reliable ROS 2 service
profiles per workload. The two non-blocking profiles isolate the change in
buffer request. The two 4 MiB profiles isolate the change in send policy.
All 48 runs completed and passed socket verification, with no startup
retries. Each condition ran once.

## Mean round-trip latency

All times are in milliseconds. Each row gives the client and server languages
in that order. The last column shows the percentage change in ROS 2 mean
latency when increasing the request from 208 KiB to 4 MiB with non-blocking
sends. Negative values indicate faster replies. Percentages use unrounded
means.

| Payload | Client → server | RPP TCP | ROS 2 208 KiB non-blocking | ROS 2 4 MiB non-blocking | ROS 2 4 MiB blocking | Buffer effect |
|---|---|---:|---:|---:|---:|---:|
| 64 KiB | C++ → C++ | 0.503 | 1.233 | 3.415 | 4.205 | +177.0% |
| 64 KiB | C++ → Python | 0.523 | 1.401 | 2.223 | 4.976 | +58.7% |
| 64 KiB | Python → C++ | 1.902 | 4.617 | 4.338 | 4.524 | −6.0% |
| 64 KiB | Python → Python | 1.220 | 5.601 | 3.192 | 1.715 | −43.0% |
| 1 MiB | C++ → C++ | 1.252 | 9.210 | 18.328 | 8.033 | +99.0% |
| 1 MiB | C++ → Python | 3.277 | 17.124 | 21.898 | 22.133 | +27.9% |
| 1 MiB | Python → C++ | 5.008 | 11.017 | 9.282 | 12.705 | −15.8% |
| 1 MiB | Python → Python | 1.422 | 10.258 | 11.687 | 12.122 | +13.9% |
| 10 MiB | C++ → C++ | 5.419 | 81.499 | 114.363 | 131.666 | +40.3% |
| 10 MiB | C++ → Python | 9.832 | 89.020 | 147.075 | 113.624 | +65.2% |
| 10 MiB | Python → C++ | 11.032 | 81.146 | 126.849 | 114.818 | +56.3% |
| 10 MiB | Python → Python | 12.069 | 81.865 | 109.079 | 123.143 | +33.2% |

At 10 MiB, RPP completed all 1,200 scheduled exchanges within one 33.33 ms
period. Each ROS 2 profile had 1,200 scheduled exchanges across the four
language pairs. None finished within one period. All attempted ROS 2 calls
eventually returned, and the sender skipped expired releases.

## Scope and provenance

- One Intel Core i7-10750H host, ROS 2 Lyrical, `rmw_fastrtps_cpp`, TCP loopback
  and separate client and server processes.
- Randomized order with seed 17, 2 s warmup, 10 s measurement at 30 Hz,
  reused application buffers and one outstanding echo request.
- [Experiment procedure](../benchmarks/communication.md#verify-tcp-socket-buffers)
  with `./run_all.sh --tcp-fairness --repeats 1` from the communication directory.
- Original results in `~/.cache/rpp-communication-v2/results (2)/tcp-fairness/`.
  The table uses `mean_us` in `summary.csv`. The endpoint XML files,
  `tcp_buffers.json` and `environment.json` document the settings.
- SHA-256 of `summary.csv` is
  `53692c01fb5e31e7de23af7256912441869aa280796ac86da65f72842714eba8`.

The 12 workloads share one RPP measurement each across three ROS 2
comparisons. The individual exchanges within a run do not provide independent
repetitions. Keep this sensitivity check separate from the primary estimates.
