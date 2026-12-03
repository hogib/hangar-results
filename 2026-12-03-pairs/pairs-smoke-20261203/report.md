# bench/pairs: a smoke run of the harness

**A smoke run of the harness, not a measurement: too short and too few repetitions for any figure below to be quoted.**

1 session(s), 48 runs kept. A cell is the median over the runs, with a 95 % bootstrap interval of that median in brackets where there are three runs or more. † marks a figure with a flagged run in it; ‡ a percentile no single run had the samples for, taken over the pooled samples of all runs; "n/a" one for which even those are too few. bench/pairs/README.md is the protocol.

## Sessions

| session | machine | kernel | governor | plan | seed | runs | repeated | not clean | preflight |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-03-bbc639d8 | Raspberry Pi 5 Model B Rev 1.0 | 6.8.0-1048-raspi | performance | 68854a5b | 1745219512 | 48 | 0 | 0 | clean: preflight (measure): 14 ok, 0 warn, 0 FAIL |

Socket buffer limits (net.core), which bound what a system that asks for a larger buffer gets: 2026-12-03-bbc639d8: rmem_max 212992, rmem_default 212992.

Pinned: 2026-12-03-bbc639d8: publisher CPU 3, subscribers [2], helpers [0, 1].
Priority class: SCHED_OTHER, nice 0: every process of every system inherits it from the driver, except under a condition that says realtime.

## Systems

| system | what | version | built with | not like for like |
|---|---|---|---|---|
| `null` | the harness alone: a pointer handed over in one thread, nothing sent | none: a pointer handed over in one thread | Clang 22.1.8; zig cc -target aarch64-linux-musl -mcpu=cortex_a72 -std=c11 -Wall -Wextra -pedantic -pthread -O3 | Not a system: the floor. What its row shows is the cost of the two clock readings and, under "intended", the schedule's own lateness. One process, so no subscriber count above 1, no start-up, and its CPU is the publisher loop's. |
| `hangar` | hangar, lib/hg: a topic with a 16-slot ring in shared memory, the reader woken by one futex | lib/hg b24f3d2 | Clang 22.1.8; zig cc -target aarch64-linux-musl -mcpu=cortex_a72 -std=c11 -Wall -Wextra -pedantic -pthread -O3 | The message is copied into the ring and out of it. A reader that falls 16 messages behind loses the oldest (counted as lost): the writer never waits. The bare transport: no wiring, no references, no staleness. A vehicle's modules do more (`hangar-module`); this row is what stands beside the other systems' transports, which do none of it either. |
| `hangar-module` | hangar as a vehicle's module runs it: wired, the topic's rate declared, the references its manifest calls for | lib/hg b24f3d2 | Clang 22.1.8; zig cc -target aarch64-linux-musl -mcpu=cortex_a72 -std=c11 -Wall -Wextra -pedantic -pthread -O3 | WHAT A VEHICLE RUNS. The same transport as `hangar`, with what the library does for a module under the manager and the bare transport leaves out: the process has a wiring (written by itself here, as the manager would hand it) and calls hg_init; every read says whether its topic is stale against its declared rate; every publish records a reference to the message last read from each topic its manifest names as Inputs, and whether any was stale. In a pair the topic has no Inputs, as most of a vehicle's sensor topics have none; in the graph the Inputs are the profile's (two of sixteen topics). The difference from `hangar` is what that costs. |

## Latency, publish call to the reader's hands, median (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | 0.076 (n=2) | 5.63 (n=2) | 5.57 (n=2) |
| 4096 B | 500 Hz | 1 | quiet | 0.076 (n=2) | 6.59 (n=2) | 6.53 (n=2) |
| 256 B | 500 Hz | 1 | quiet | 0.076 (n=2) | 5.63 (n=2) | 5.70 (n=2) |
| 256 B | 500 Hz | 2 | quiet | not run | 10.6 (n=2) | 8.64 (n=2) |
| 256 B | 500 Hz | 1 | load1 | 0.076 (n=2) | 5.70 (n=2) | 5.63 (n=2) |

## The same, the largest sample of a run (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | 4.51 (n=2) | 6.21 (n=2) | 7.87 (n=2) |
| 4096 B | 500 Hz | 1 | quiet | 0.111 (n=2) | 70.9 (n=2) | 10.3 (n=2) |
| 256 B | 500 Hz | 1 | quiet | 0.166 (n=2) | 7.88 (n=2) | 16.7 (n=2) |
| 256 B | 500 Hz | 2 | quiet | not run | 181 (n=2) | 195 (n=2) |
| 256 B | 500 Hz | 1 | load1 | 0.333 (n=2) | 8.98 (n=2) | 9.37 (n=2) |

## Latency from the intended publish time, median (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | 3.90 (n=2) | 9.73 (n=2) | 9.47 (n=2) |
| 4096 B | 500 Hz | 1 | quiet | 3.94 (n=2) | 10.6 (n=2) | 10.6 (n=2) |
| 256 B | 500 Hz | 1 | quiet | 3.90 (n=2) | 9.60 (n=2) | 9.73 (n=2) |
| 256 B | 500 Hz | 2 | quiet | not run | 14.7 (n=2) | 14.2 (n=2) |
| 256 B | 500 Hz | 1 | load1 | 3.84 (n=2) | 9.47 (n=2) | 9.47 (n=2) |

## Messages lost, % of those published in the measured part

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | 0 (n=2) | 0 (n=2) | 0 (n=2) |
| 4096 B | 500 Hz | 1 | quiet | 0 (n=2) | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 1 | quiet | 0 (n=2) | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 2 | quiet | not run | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 1 | load1 | 0 (n=2) | 0 (n=2) | 0 (n=2) |

## Delivered twice / out of order / with a wrong fill / views dropped: messages, summed over the runs

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 4096 B | 500 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 500 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 500 Hz | 2 | quiet | not run | 0/0/0/0 | 0/0/0/0 |
| 256 B | 500 Hz | 1 | load1 | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |

## Publishes more than a period late, %

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | – | 0 (n=2) | 0 (n=2) |
| 4096 B | 500 Hz | 1 | quiet | – | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 1 | quiet | – | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 2 | quiet | not run | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 1 | load1 | – | 0 (n=2) | 0 (n=2) |

## CPU, every process of the system, % of one core

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | 0 (n=2) | 0 (n=2) | 0 (n=2) |
| 4096 B | 500 Hz | 1 | quiet | 0 (n=2) | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 1 | quiet | 0 (n=2) | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 2 | quiet | not run | 0 (n=2) | 0 (n=2) |
| 256 B | 500 Hz | 1 | load1 | 0 (n=2) | 0 (n=2) | 0 (n=2) |

## Memory, every process of the system, kB

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 500 Hz | 1 | quiet | 106 (n=2) | 464 (n=2) | 652 (n=2) |
| 4096 B | 500 Hz | 1 | quiet | 108 (n=2) | 594 (n=2) | 790 (n=2) |
| 256 B | 500 Hz | 1 | quiet | 108 (n=2) | 464 (n=2) | 662 (n=2) |
| 256 B | 500 Hz | 2 | quiet | not run | 714 (n=2) | 1 004 (n=2) |
| 256 B | 500 Hz | 1 | load1 | 108 (n=2) | 470 (n=2) | 660 (n=2) |

PSS where this user may read it; RSS (/proc/<pid>/statm, which counts shared pages in full) for: hangar-module: mod-bridge, hangar-module: mod-console, hangar-module: mod-encoder, hangar-module: mod-hangard, hangar-module: mod-mavlink, hangar-module: mod-mux, hangar-module: mod-recorder, hangar-module: mod-safety, hangar-module: pub, hangar-module: sub0, hangar-module: sub1, hangar: mod-bridge, hangar: mod-console, hangar: mod-encoder, hangar: mod-hangard, hangar: mod-mavlink, hangar: mod-mux, hangar: mod-recorder, hangar: mod-safety, hangar: pub, hangar: sub0, hangar: sub1.

## A subscriber started, to its first message (ms)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 256 B | 500 Hz | 1 | quiet | not run | 3.32 (n=2) | 3.48 (n=2) |

## A subscriber killed and started again, to its first message (ms)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 256 B | 500 Hz | 1 | quiet | not run | 3.36 (n=2) | 4.68 (n=2) |

## Percentiles not printed

- Latency from the intended publish time, median (µs), startup/256B/500Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 2 together 0; p50 needs 200
- Latency from the intended publish time, median (µs), startup/256B/500Hz/1sub/quiet, `hangar`: a run has 0 samples and all 2 together 0; p50 needs 200
- Latency, publish call to the reader's hands, median (µs), startup/256B/500Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 2 together 0; p50 needs 200
- Latency, publish call to the reader's hands, median (µs), startup/256B/500Hz/1sub/quiet, `hangar`: a run has 0 samples and all 2 together 0; p50 needs 200
- The same, 99.9th percentile (µs), latency/256B/500Hz/1sub/load1, `hangar-module`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/500Hz/1sub/load1, `hangar`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/500Hz/1sub/load1, `null`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/500Hz/1sub/quiet, `hangar-module`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/500Hz/1sub/quiet, `hangar`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/500Hz/1sub/quiet, `null`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/500Hz/2sub/quiet, `hangar-module`: a run has 1000 samples and all 2 together 2000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/500Hz/2sub/quiet, `hangar`: a run has 1000 samples and all 2 together 2000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/32B/500Hz/1sub/quiet, `hangar-module`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/32B/500Hz/1sub/quiet, `hangar`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/32B/500Hz/1sub/quiet, `null`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/4096B/500Hz/1sub/quiet, `hangar-module`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/4096B/500Hz/1sub/quiet, `hangar`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/4096B/500Hz/1sub/quiet, `null`: a run has 500 samples and all 2 together 1000; p999 needs 100000
- The same, 99.9th percentile (µs), startup/256B/500Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 2 together 0; p999 needs 100000
- The same, 99.9th percentile (µs), startup/256B/500Hz/1sub/quiet, `hangar`: a run has 0 samples and all 2 together 0; p999 needs 100000
- The same, 99th percentile (µs), latency/256B/500Hz/1sub/load1, `hangar-module`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/500Hz/1sub/load1, `hangar`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/500Hz/1sub/load1, `null`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/500Hz/1sub/quiet, `hangar-module`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/500Hz/1sub/quiet, `hangar`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/500Hz/1sub/quiet, `null`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/500Hz/2sub/quiet, `hangar-module`: a run has 1000 samples and all 2 together 2000; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/500Hz/2sub/quiet, `hangar`: a run has 1000 samples and all 2 together 2000; p99 needs 10000
- The same, 99th percentile (µs), latency/32B/500Hz/1sub/quiet, `hangar-module`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/32B/500Hz/1sub/quiet, `hangar`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/32B/500Hz/1sub/quiet, `null`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/4096B/500Hz/1sub/quiet, `hangar-module`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/4096B/500Hz/1sub/quiet, `hangar`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), latency/4096B/500Hz/1sub/quiet, `null`: a run has 500 samples and all 2 together 1000; p99 needs 10000
- The same, 99th percentile (µs), startup/256B/500Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 2 together 0; p99 needs 10000
- The same, 99th percentile (µs), startup/256B/500Hz/1sub/quiet, `hangar`: a run has 0 samples and all 2 together 0; p99 needs 10000

## A whole graph: rov-vehicle, quiet

the vehicle's role of the lab BlueROV2: profiles/rov-vehicle with the bridge, the serial line and the camera's encoder. 8 processes, 16 topics, 53 subscriptions; 474 messages a second published and 1406 delivered, for 3 s a run. Every system runs the same processes with the same publications and subscriptions (bench/pairs/README.md, "A vehicle's graph"); helpers are counted in the cost.

### The whole graph

| | `hangar` | `hangar-module` |
|---|---|---|
| CPU, every process and helper, % of one core | 1.75 (n=2) | 2.00 (n=2) |
| of which helpers | 0 (n=2) | 0 (n=2) |
| Memory, every process and helper, kB | 4 852 (n=2) | 5 558 (n=2) |
| of which helpers | 0 (n=2) | 0 (n=2) |
| Processes, helpers included | 8.00 (n=2) | 8.00 (n=2) |
| Latency over every delivery, median (µs) | 8.96 (n=2) | 8.96 (n=2) |
| the same, 99th percentile (µs) | – | – |
| the same, 99.9th percentile (µs) | – | – |
| the same, the largest sample of a run (µs) | 41.9 (n=2) | 43.5 (n=2) |
| Deliveries measured, a run | 4 218 (n=2) | 4 218 (n=2) |
| Deliveries missing in a subscription's counts, a run | 0 (n=2) | 0 (n=2) |
| Publications that failed, a run | 0 (n=2) | 0 (n=2) |

### Latency by topic, median (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 8.45 (n=2) | 8.58 (n=2) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 6.66 (n=2) | 6.66 (n=2) |
| `nav.imu` | 64 B | 50 Hz | 3 | 4.22 (n=2) | 4.35 (n=2) |
| `nav.depth` | 16 B | 50 Hz | 5 | 5.50 (n=2) | 5.38 (n=2) |
| `thr.out` | 16 B | 50 Hz | 2 | 15.5 (n=2) | 15.6 (n=2) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 8.96 (n=2) | 9.09 (n=2) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 9.73 (n=2) | 9.60 (n=2) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 5.44 (n=2) | 5.50 (n=2) |
| `video.index` | 128 B | 30 Hz | 3 | 10.2 (n=2) | 10.1 (n=2) |

### Latency by topic, the largest sample of a run (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `hangar.vehicle.system` | 128 B | 1 Hz | 4 | 24.1 (n=2) | 24.6 (n=2) |
| `hangar.vehicle.modules` | 256 B | 1 Hz | 4 | 16.6 (n=2) | 17.1 (n=2) |
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 13.6 (n=2) | 18.2 (n=2) |
| `ardusub.state` | 256 B | 10 Hz | 4 | 34.5 (n=2) | 34.0 (n=2) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 29.2 (n=2) | 28.6 (n=2) |
| `nav.imu` | 64 B | 50 Hz | 3 | 27.9 (n=2) | 27.1 (n=2) |
| `nav.depth` | 16 B | 50 Hz | 5 | 39.1 (n=2) | 43.5 (n=2) |
| `power.battery` | 16 B | 2 Hz | 4 | 21.5 (n=2) | 20.0 (n=2) |
| `thr.out` | 16 B | 50 Hz | 2 | 24.9 (n=2) | 26.7 (n=2) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 15.0 (n=2) | 16.2 (n=2) |
| `mux.state` | 64 B | 10 Hz | 3 | 19.2 (n=2) | 21.1 (n=2) |
| `safety.state` | 128 B | 10 Hz | 5 | 30.2 (n=2) | 29.2 (n=2) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 27.9 (n=2) | 16.3 (n=2) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 23.5 (n=2) | 10.6 (n=2) |
| `bridge.vehicle.link` | 512 B | 10 Hz | 3 | 25.9 (n=2) | 23.0 (n=2) |
| `video.index` | 128 B | 30 Hz | 3 | 15.4 (n=2) | 15.5 (n=2) |

A percentile is printed only where a run has the samples for it (200 for the median, 10 000 for the 99th): a topic at 1 Hz has neither in a run of a minute, and shows its largest sample only.

## Runs repeated, flagged, failed or not run

| session | round | cell | system | attempt | what | before → after |
|---|---|---|---|---|---|---|
| 2026-12-03-bbc639d8 | 0 | startup/256B/500Hz/1sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 0 | latency/256B/500Hz/1sub/rt | `hangar-module` | 0 | NOT RUN: real time is not permitted to this user here | – → – |
| 2026-12-03-bbc639d8 | 0 | latency/256B/500Hz/1sub/rt | `hangar` | 0 | NOT RUN: real time is not permitted to this user here | – → – |
| 2026-12-03-bbc639d8 | 0 | latency/256B/500Hz/1sub/rt | `null` | 0 | NOT RUN: real time is not permitted to this user here | – → – |
| 2026-12-03-bbc639d8 | 0 | latency/256B/500Hz/2sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 0 | graph/rov-vehicle/quiet | `null` | 0 | NOT RUN: not a system | – → – |
| 2026-12-03-bbc639d8 | 1 | latency/256B/500Hz/2sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 1 | startup/256B/500Hz/1sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 1 | graph/rov-vehicle/quiet | `null` | 0 | NOT RUN: not a system | – → – |
| 2026-12-03-bbc639d8 | 1 | latency/256B/500Hz/1sub/rt | `hangar` | 0 | NOT RUN: real time is not permitted to this user here | – → – |
| 2026-12-03-bbc639d8 | 1 | latency/256B/500Hz/1sub/rt | `hangar-module` | 0 | NOT RUN: real time is not permitted to this user here | – → – |
| 2026-12-03-bbc639d8 | 1 | latency/256B/500Hz/1sub/rt | `null` | 0 | NOT RUN: real time is not permitted to this user here | – → – |
