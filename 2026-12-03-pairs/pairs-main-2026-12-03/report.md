# The main comparison: each system as its users run it, every cell, ten rounds

1 session(s), 59 runs kept. A cell is the median over the runs, with a 95 % bootstrap interval of that median in brackets where there are three runs or more. † marks a figure with a flagged run in it; ‡ a percentile no single run had the samples for, taken over the pooled samples of all runs; "n/a" one for which even those are too few. bench/pairs/README.md is the protocol.

## Sessions

| session | machine | kernel | governor | plan | seed | runs | repeated | not clean | preflight |
|---|---|---|---|---|---|---|---|---|---|
| 2026-12-03-bbc639d8 | Raspberry Pi 5 Model B Rev 1.0 | 6.8.0-1048-raspi | performance | 04e412a5 | 1106134572 | 59 | 0 | 0 | clean: preflight (measure): 14 ok, 0 warn, 0 FAIL |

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
| 32 B | 100 Hz | 1 | quiet | 0.076 (n=1) | 5.76 (n=1) | 5.76 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 0.076 (n=1) | 5.89 (n=1) | 5.89 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 0.076 (n=1) | 6.66 (n=1) | 6.66 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 0.085 (n=2) | 15.6 (n=2) | 15.6 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 0.076 (n=1) | 369 (n=1) | 352 (n=1) |
| 256 B | 10 Hz | 1 | quiet | 0.094 (n=1) | 6.02 (n=1) | 6.02 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 0.076 (n=1) | 5.89 (n=1) | 5.89 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 0.076 (n=1) | 5.50 (n=1) | 5.50 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 13.7 (n=2) | 13.3 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 25.1 (n=1) | 25.1 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 46.1 (n=1) | 46.1 (n=1) |
| 1048576 B | 30 Hz | 1 | quiet | 0.076 (n=1) | 377 (n=1) | 385 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 0.076 (n=1) | 6.66 (n=1) | 6.02 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 0.076 (n=1) | 5.25 (n=1) | 5.25 (n=1) |

## The same, 99th percentile (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 0.094 (n=1) | 7.42 (n=1) | 7.42 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 0.094 (n=1) | 7.42 (n=1) | 8.70 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 0.094 (n=1) | 7.55 (n=1) | 7.94 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 0.131 (n=2) | 17.7 (n=2) | 18.4 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 0.360 (n=1) | 434 (n=1) | 418 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 0.094 (n=1) | 6.02 (n=1) | 6.14 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 0.094 (n=1) | 5.89 (n=1) | 5.89 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 16.0 (n=2) | 14.0 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 34.8 (n=1) | 34.8 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 73.7 (n=1) | 73.7 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 0.094 (n=1) | 9.22 (n=1) | 6.40 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 0.094 (n=1) | 5.38 (n=1) | 5.38 (n=1) |

## The same, 99.9th percentile (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 256 B | 1000 Hz | 1 | quiet | 0.094 (n=1) | 6.53 (n=1) | 7.94 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 0.094 (n=1) | 6.02 (n=1) | 6.02 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 17.9 (n=2) | 14.5 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 34.8 (n=1) | 34.8 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 73.7 (n=1) | 73.7 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 0.094 (n=1) | 2 473 (n=1) | 221 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 0.094 (n=1) | 5.63 (n=1) | 5.76 (n=1) |

## The same, the largest sample of a run (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 11.8 (n=1) | 234 (n=1) | 54.5 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 9.69 (n=1) | 23.7 (n=1) | 2 915 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 17.8 (n=1) | 193 (n=1) | 22.0 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 11.2 (n=2) | 1 209 (n=2) | 66.3 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 9.74 (n=1) | 669 (n=1) | 543 (n=1) |
| 256 B | 10 Hz | 1 | quiet | 7.61 (n=1) | 14.8 (n=1) | 17.4 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 9.87 (n=1) | 62.5 (n=1) | 253 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 10.6 (n=1) | 283 (n=1) | 205 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 628 (n=2) | 613 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 509 (n=1) | 556 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 1 293 (n=1) | 1 359 (n=1) |
| 1048576 B | 30 Hz | 1 | quiet | 8.69 (n=1) | 535 (n=1) | 873 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 11.6 (n=1) | 2 473 (n=1) | 3 013 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 10.6 (n=1) | 14.4 (n=1) | 18.2 (n=1) |

## Latency from the intended publish time, median (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 4.22 (n=1) | 9.98 (n=1) | 9.98 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 4.22 (n=1) | 9.98 (n=1) | 9.98 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 4.22 (n=1) | 11.0 (n=1) | 11.0 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 5.89 (n=2) | 21.5 (n=2) | 21.5 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 111 (n=1) | 401 (n=1) | 385 (n=1) |
| 256 B | 10 Hz | 1 | quiet | 4.74 (n=1) | 10.8 (n=1) | 10.8 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 4.10 (n=1) | 9.98 (n=1) | 9.98 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 3.58 (n=1) | 9.22 (n=1) | 9.22 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 18.4 (n=2) | 16.9 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 29.2 (n=1) | 29.2 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 50.2 (n=1) | 50.2 (n=1) |
| 1048576 B | 30 Hz | 1 | quiet | 115 (n=1) | 418 (n=1) | 426 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 4.03 (n=1) | 10.8 (n=1) | 9.47 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 3.39 (n=1) | 8.96 (n=1) | 8.70 (n=1) |

## The same, 99th percentile (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 5.12 (n=1) | 12.5 (n=1) | 12.5 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 4.86 (n=1) | 12.0 (n=1) | 13.6 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 4.99 (n=1) | 12.3 (n=1) | 12.5 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 7.68 (n=2) | 24.1 (n=2) | 24.6 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 115 (n=1) | 475 (n=1) | 459 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 4.22 (n=1) | 10.2 (n=1) | 10.2 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 3.97 (n=1) | 9.98 (n=1) | 9.98 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 20.2 (n=2) | 18.4 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 38.9 (n=1) | 38.9 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 77.8 (n=1) | 77.8 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 4.22 (n=1) | 16.9 (n=1) | 15.6 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 3.58 (n=1) | 8.96 (n=1) | 8.96 (n=1) |

## The same, 99.9th percentile (µs)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 256 B | 1000 Hz | 1 | quiet | 4.48 (n=1) | 11.0 (n=1) | 12.3 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 4.22 (n=1) | 9.98 (n=1) | 9.98 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 27.9 (n=2) | 18.7 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 39.9 (n=1) | 38.9 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 77.8 (n=1) | 77.8 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 4.74 (n=1) | 2 477 (n=1) | 2 949 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 3.84 (n=1) | 9.22 (n=1) | 9.47 (n=1) |

## Messages lost, % of those published in the measured part

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 0 (n=2) | 0 (n=2) | 0 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 256 B | 10 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 0 (n=2) | 0 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 0 (n=1) | 0 (n=1) |
| 1048576 B | 30 Hz | 1 | quiet | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 0 (n=1) | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 0 (n=1) | 0 (n=1) | 0 (n=1) |

## Delivered twice / out of order / with a wrong fill / views dropped: messages, summed over the runs

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 100 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 4096 B | 100 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 65536 B | 100 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 1048576 B | 100 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 10 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 1000 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 10000 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 1000 Hz | 2 | quiet | not run | 0/0/0/0 | 0/0/0/0 |
| 256 B | 1000 Hz | 4 | quiet | not run | 0/0/0/0 | 0/0/0/0 |
| 256 B | 1000 Hz | 8 | quiet | not run | 0/0/0/0 | 0/0/0/0 |
| 1048576 B | 30 Hz | 1 | quiet | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 1000 Hz | 1 | load2 | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |
| 256 B | 1000 Hz | 1 | realtime | 0/0/0/0 | 0/0/0/0 | 0/0/0/0 |

## Publishes more than a period late, %

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | – | 0 (n=1) | 0 (n=1) |
| 256 B | 100 Hz | 1 | quiet | – | 0 (n=1) | 0 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | – | 0 (n=1) | 0 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | – | 0 (n=2) | 0 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | – | 0 (n=1) | 0 (n=1) |
| 256 B | 10 Hz | 1 | quiet | – | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | – | 0 (n=1) | 0.002 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | – | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 0.013 (n=2) | 0 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 0 (n=1) | 0.001 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 0 (n=1) | 0 (n=1) |
| 1048576 B | 30 Hz | 1 | quiet | – | 0 (n=1) | 0 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | – | 0 (n=1) | 0.342 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | – | 0 (n=1) | 0 (n=1) |

## CPU, every process of the system, % of one core

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 0.042 (n=1) | 0.118 (n=1) | 0.118 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 0.042 (n=1) | 0.118 (n=1) | 0.118 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 0.042 (n=1) | 0.118 (n=1) | 0.126 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 0.059 (n=2) | 0.235 (n=2) | 0.235 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 1.10 (n=1) | 4.07 (n=1) | 3.91 (n=1) |
| 256 B | 10 Hz | 1 | quiet | 0 (n=1) | 0.016 (n=1) | 0.016 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 0.404 (n=1) | 1.20 (n=1) | 1.19 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 3.90 (n=1) | 11.5 (n=1) | 11.5 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 2.17 (n=2) | 2.01 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 3.97 (n=1) | 3.93 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 7.46 (n=1) | 7.47 (n=1) |
| 1048576 B | 30 Hz | 1 | quiet | 0.336 (n=1) | 1.27 (n=1) | 1.29 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 0.414 (n=1) | 1.49 (n=1) | 1.20 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 0.343 (n=1) | 1.06 (n=1) | 1.06 (n=1) |

## Memory, every process of the system, kB

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 32 B | 100 Hz | 1 | quiet | 116 (n=1) | 456 (n=1) | 664 (n=1) |
| 256 B | 100 Hz | 1 | quiet | 116 (n=1) | 472 (n=1) | 664 (n=1) |
| 4096 B | 100 Hz | 1 | quiet | 120 (n=1) | 596 (n=1) | 800 (n=1) |
| 65536 B | 100 Hz | 1 | quiet | 180 (n=2) | 2 644 (n=2) | 2 832 (n=1) |
| 1048576 B | 100 Hz | 1 | quiet | 1 140 (n=1) | 35 276 (n=1) | 35 476 (n=1) |
| 256 B | 10 Hz | 1 | quiet | 112 (n=1) | 480 (n=1) | 668 (n=1) |
| 256 B | 1000 Hz | 1 | quiet | 128 (n=1) | 492 (n=1) | 672 (n=1) |
| 256 B | 10000 Hz | 1 | quiet | 140 (n=1) | 504 (n=1) | 692 (n=1) |
| 256 B | 1000 Hz | 2 | quiet | not run | 756 (n=2) | 1 034 (n=2) |
| 256 B | 1000 Hz | 4 | quiet | not run | 1 272 (n=1) | 1 748 (n=1) |
| 256 B | 1000 Hz | 8 | quiet | not run | 2 340 (n=1) | 3 172 (n=1) |
| 1048576 B | 30 Hz | 1 | quiet | 1 136 (n=1) | 35 288 (n=1) | 35 480 (n=1) |
| 256 B | 1000 Hz | 1 | load2 | 128 (n=1) | 492 (n=1) | 676 (n=1) |
| 256 B | 1000 Hz | 1 | realtime | 128 (n=1) | 492 (n=1) | 680 (n=1) |

PSS where this user may read it; RSS (/proc/<pid>/statm, which counts shared pages in full) for: hangar-module: mod-bridge, hangar-module: mod-console, hangar-module: mod-encoder, hangar-module: mod-hangard, hangar-module: mod-mavlink, hangar-module: mod-mux, hangar-module: mod-recorder, hangar-module: mod-safety, hangar-module: pub, hangar-module: sub0, hangar-module: sub1, hangar-module: sub2, hangar-module: sub3, hangar-module: sub4, hangar-module: sub5, hangar-module: sub6, hangar-module: sub7, hangar: mod-bridge, hangar: mod-console, hangar: mod-encoder, hangar: mod-hangard, hangar: mod-mavlink, hangar: mod-mux, hangar: mod-recorder, hangar: mod-safety, hangar: pub, hangar: sub0, hangar: sub1, hangar: sub2, hangar: sub3, hangar: sub4, hangar: sub5, hangar: sub6, hangar: sub7.

## A subscriber started, to its first message (ms)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 256 B | 1000 Hz | 1 | quiet | not run | 3.64 (n=1) | 3.94 (n=1) |

## A subscriber killed and started again, to its first message (ms)

| size | rate | subscribers | condition | `null` | `hangar` | `hangar-module` |
|---|---|---|---|---|---|---|
| 256 B | 1000 Hz | 1 | quiet | not run | 3.80 (n=1) | 3.78 (n=1) |

## Percentiles not printed

- Latency from the intended publish time, median (µs), startup/256B/1000Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 1 together 0; p50 needs 200
- Latency from the intended publish time, median (µs), startup/256B/1000Hz/1sub/quiet, `hangar`: a run has 0 samples and all 1 together 0; p50 needs 200
- Latency, publish call to the reader's hands, median (µs), startup/256B/1000Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 1 together 0; p50 needs 200
- Latency, publish call to the reader's hands, median (µs), startup/256B/1000Hz/1sub/quiet, `hangar`: a run has 0 samples and all 1 together 0; p50 needs 200
- The same, 99.9th percentile (µs), latency/1048576B/100Hz/1sub/quiet, `hangar-module`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/1048576B/100Hz/1sub/quiet, `hangar`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/1048576B/100Hz/1sub/quiet, `null`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/1048576B/30Hz/1sub/quiet, `hangar-module`: a run has 3600 samples and all 1 together 3600; p999 needs 100000
- The same, 99.9th percentile (µs), latency/1048576B/30Hz/1sub/quiet, `hangar`: a run has 3600 samples and all 1 together 3600; p999 needs 100000
- The same, 99.9th percentile (µs), latency/1048576B/30Hz/1sub/quiet, `null`: a run has 3600 samples and all 1 together 3600; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/100Hz/1sub/quiet, `hangar-module`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/100Hz/1sub/quiet, `hangar`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/100Hz/1sub/quiet, `null`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/10Hz/1sub/quiet, `hangar-module`: a run has 1200 samples and all 1 together 1200; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/10Hz/1sub/quiet, `hangar`: a run has 1200 samples and all 1 together 1200; p999 needs 100000
- The same, 99.9th percentile (µs), latency/256B/10Hz/1sub/quiet, `null`: a run has 1200 samples and all 1 together 1200; p999 needs 100000
- The same, 99.9th percentile (µs), latency/32B/100Hz/1sub/quiet, `hangar-module`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/32B/100Hz/1sub/quiet, `hangar`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/32B/100Hz/1sub/quiet, `null`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/4096B/100Hz/1sub/quiet, `hangar-module`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/4096B/100Hz/1sub/quiet, `hangar`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/4096B/100Hz/1sub/quiet, `null`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/65536B/100Hz/1sub/quiet, `hangar-module`: a run has 12000 samples and all 1 together 12000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/65536B/100Hz/1sub/quiet, `hangar`: a run has 12000 samples and all 2 together 24000; p999 needs 100000
- The same, 99.9th percentile (µs), latency/65536B/100Hz/1sub/quiet, `null`: a run has 12000 samples and all 2 together 24000; p999 needs 100000
- The same, 99.9th percentile (µs), startup/256B/1000Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 1 together 0; p999 needs 100000
- The same, 99.9th percentile (µs), startup/256B/1000Hz/1sub/quiet, `hangar`: a run has 0 samples and all 1 together 0; p999 needs 100000
- The same, 99th percentile (µs), latency/1048576B/30Hz/1sub/quiet, `hangar-module`: a run has 3600 samples and all 1 together 3600; p99 needs 10000
- The same, 99th percentile (µs), latency/1048576B/30Hz/1sub/quiet, `hangar`: a run has 3600 samples and all 1 together 3600; p99 needs 10000
- The same, 99th percentile (µs), latency/1048576B/30Hz/1sub/quiet, `null`: a run has 3600 samples and all 1 together 3600; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/10Hz/1sub/quiet, `hangar-module`: a run has 1200 samples and all 1 together 1200; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/10Hz/1sub/quiet, `hangar`: a run has 1200 samples and all 1 together 1200; p99 needs 10000
- The same, 99th percentile (µs), latency/256B/10Hz/1sub/quiet, `null`: a run has 1200 samples and all 1 together 1200; p99 needs 10000
- The same, 99th percentile (µs), startup/256B/1000Hz/1sub/quiet, `hangar-module`: a run has 0 samples and all 1 together 0; p99 needs 10000
- The same, 99th percentile (µs), startup/256B/1000Hz/1sub/quiet, `hangar`: a run has 0 samples and all 1 together 0; p99 needs 10000

## A whole graph: rov-vehicle, quiet

the vehicle's role of the lab BlueROV2: profiles/rov-vehicle with the bridge, the serial line and the camera's encoder. 8 processes, 16 topics, 53 subscriptions; 474 messages a second published and 1406 delivered, for 120 s a run. Every system runs the same processes with the same publications and subscriptions (bench/pairs/README.md, "A vehicle's graph"); helpers are counted in the cost.

### The whole graph

| | `hangar` | `hangar-module` |
|---|---|---|
| CPU, every process and helper, % of one core | 1.98 (n=1) | 1.98 (n=1) |
| of which helpers | 0 (n=1) | 0 (n=1) |
| Memory, every process and helper, kB | 4 916 (n=1) | 5 640 (n=1) |
| of which helpers | 0 (n=1) | 0 (n=1) |
| Processes, helpers included | 8.00 (n=1) | 8.00 (n=1) |
| Latency over every delivery, median (µs) | 9.22 (n=1) | 9.22 (n=1) |
| the same, 99th percentile (µs) | 29.7 (n=1) | 29.2 (n=1) |
| the same, 99.9th percentile (µs) | 36.9 (n=1) | 38.9 (n=1) |
| the same, the largest sample of a run (µs) | 76.2 (n=1) | 102 (n=1) |
| Deliveries measured, a run | 168 720 (n=1) | 168 720 (n=1) |
| Deliveries missing in a subscription's counts, a run | 0 (n=1) | 0 (n=1) |
| Publications that failed, a run | 0 (n=1) | 0 (n=1) |

### Latency by topic, median (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `hangar.vehicle.system` | 128 B | 1 Hz | 4 | 13.1 (n=1) | 13.1 (n=1) |
| `hangar.vehicle.modules` | 256 B | 1 Hz | 4 | 6.14 (n=1) | 6.02 (n=1) |
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 8.70 (n=1) | 8.96 (n=1) |
| `ardusub.state` | 256 B | 10 Hz | 4 | 10.8 (n=1) | 10.8 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 6.91 (n=1) | 6.91 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 4.48 (n=1) | 4.48 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 5.63 (n=1) | 5.63 (n=1) |
| `power.battery` | 16 B | 2 Hz | 4 | 15.4 (n=1) | 15.4 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 15.6 (n=1) | 15.6 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 9.22 (n=1) | 9.22 (n=1) |
| `mux.state` | 64 B | 10 Hz | 3 | 6.27 (n=1) | 6.27 (n=1) |
| `safety.state` | 128 B | 10 Hz | 5 | 11.5 (n=1) | 11.8 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 9.98 (n=1) | 9.98 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 5.63 (n=1) | 5.63 (n=1) |
| `bridge.vehicle.link` | 512 B | 10 Hz | 3 | 7.42 (n=1) | 7.42 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 10.5 (n=1) | 10.5 (n=1) |

### Latency by topic, 99th percentile (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 13.8 (n=1) | 13.8 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 26.1 (n=1) | 25.6 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 24.1 (n=1) | 24.1 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 31.7 (n=1) | 32.3 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 21.0 (n=1) | 21.0 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 14.3 (n=1) | 14.6 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 15.6 (n=1) | 15.6 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 10.8 (n=1) | 10.8 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 15.6 (n=1) | 15.6 (n=1) |

### Latency by topic, the largest sample of a run (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `hangar.vehicle.system` | 128 B | 1 Hz | 4 | 34.1 (n=1) | 36.0 (n=1) |
| `hangar.vehicle.modules` | 256 B | 1 Hz | 4 | 25.7 (n=1) | 29.1 (n=1) |
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 21.7 (n=1) | 77.9 (n=1) |
| `ardusub.state` | 256 B | 10 Hz | 4 | 47.6 (n=1) | 58.3 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 49.5 (n=1) | 73.9 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 44.1 (n=1) | 69.8 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 55.8 (n=1) | 102 (n=1) |
| `power.battery` | 16 B | 2 Hz | 4 | 33.5 (n=1) | 37.3 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 36.1 (n=1) | 61.0 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 36.1 (n=1) | 45.4 (n=1) |
| `mux.state` | 64 B | 10 Hz | 3 | 34.4 (n=1) | 30.0 (n=1) |
| `safety.state` | 128 B | 10 Hz | 5 | 46.8 (n=1) | 39.5 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 76.2 (n=1) | 49.8 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 28.9 (n=1) | 25.2 (n=1) |
| `bridge.vehicle.link` | 512 B | 10 Hz | 3 | 32.6 (n=1) | 25.7 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 20.8 (n=1) | 21.4 (n=1) |

A percentile is printed only where a run has the samples for it (200 for the median, 10 000 for the 99th): a topic at 1 Hz has neither in a run of a minute, and shows its largest sample only.

## A whole graph: rov-vehicle, load2

the vehicle's role of the lab BlueROV2: profiles/rov-vehicle with the bridge, the serial line and the camera's encoder. 8 processes, 16 topics, 53 subscriptions; 474 messages a second published and 1406 delivered, for 120 s a run. Every system runs the same processes with the same publications and subscriptions (bench/pairs/README.md, "A vehicle's graph"); helpers are counted in the cost.

### The whole graph

| | `hangar` | `hangar-module` |
|---|---|---|
| CPU, every process and helper, % of one core | 1.84 (n=1) | 1.85 (n=1) |
| of which helpers | 0 (n=1) | 0 (n=1) |
| Memory, every process and helper, kB | 4 924 (n=1) | 5 644 (n=1) |
| of which helpers | 0 (n=1) | 0 (n=1) |
| Processes, helpers included | 8.00 (n=1) | 8.00 (n=1) |
| Latency over every delivery, median (µs) | 20.5 (n=1) | 20.5 (n=1) |
| the same, 99th percentile (µs) | 69.6 (n=1) | 69.6 (n=1) |
| the same, 99.9th percentile (µs) | 81.9 (n=1) | 79.9 (n=1) |
| the same, the largest sample of a run (µs) | 1 075 (n=1) | 2 118 (n=1) |
| Deliveries measured, a run | 168 720 (n=1) | 168 720 (n=1) |
| Deliveries missing in a subscription's counts, a run | 0 (n=1) | 0 (n=1) |
| Publications that failed, a run | 0 (n=1) | 0 (n=1) |

### Latency by topic, median (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `hangar.vehicle.system` | 128 B | 1 Hz | 4 | 27.6 (n=1) | 25.6 (n=1) |
| `hangar.vehicle.modules` | 256 B | 1 Hz | 4 | 21.5 (n=1) | 16.9 (n=1) |
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 24.6 (n=1) | 24.6 (n=1) |
| `ardusub.state` | 256 B | 10 Hz | 4 | 30.7 (n=1) | 32.8 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 21.0 (n=1) | 21.0 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 17.4 (n=1) | 17.4 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 34.8 (n=1) | 32.8 (n=1) |
| `power.battery` | 16 B | 2 Hz | 4 | 26.6 (n=1) | 20.5 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 12.8 (n=1) | 15.1 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 15.9 (n=1) | 15.6 (n=1) |
| `mux.state` | 64 B | 10 Hz | 3 | 21.5 (n=1) | 21.5 (n=1) |
| `safety.state` | 128 B | 10 Hz | 5 | 35.8 (n=1) | 35.8 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 23.6 (n=1) | 25.1 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 18.4 (n=1) | 18.4 (n=1) |
| `bridge.vehicle.link` | 512 B | 10 Hz | 3 | 20.0 (n=1) | 20.0 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 13.8 (n=1) | 13.8 (n=1) |

### Latency by topic, 99th percentile (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 67.6 (n=1) | 54.3 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 73.7 (n=1) | 69.6 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 71.7 (n=1) | 67.6 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 71.7 (n=1) | 67.6 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 54.3 (n=1) | 42.0 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 50.2 (n=1) | 46.1 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 58.4 (n=1) | 55.3 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 46.1 (n=1) | 45.1 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 52.2 (n=1) | 44.0 (n=1) |

### Latency by topic, the largest sample of a run (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `hangar.vehicle.system` | 128 B | 1 Hz | 4 | 134 (n=1) | 63.1 (n=1) |
| `hangar.vehicle.modules` | 256 B | 1 Hz | 4 | 126 (n=1) | 54.6 (n=1) |
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 335 (n=1) | 740 (n=1) |
| `ardusub.state` | 256 B | 10 Hz | 4 | 508 (n=1) | 551 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 1 075 (n=1) | 734 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 1 071 (n=1) | 732 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 1 074 (n=1) | 730 (n=1) |
| `power.battery` | 16 B | 2 Hz | 4 | 496 (n=1) | 276 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 1 030 (n=1) | 727 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 347 (n=1) | 1 021 (n=1) |
| `mux.state` | 64 B | 10 Hz | 3 | 276 (n=1) | 227 (n=1) |
| `safety.state` | 128 B | 10 Hz | 5 | 463 (n=1) | 728 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 1 062 (n=1) | 2 118 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 1 042 (n=1) | 1 918 (n=1) |
| `bridge.vehicle.link` | 512 B | 10 Hz | 3 | 1 039 (n=1) | 1 913 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 813 (n=1) | 248 (n=1) |

A percentile is printed only where a run has the samples for it (200 for the median, 10 000 for the 99th): a topic at 1 Hz has neither in a run of a minute, and shows its largest sample only.

## A whole graph: rov-vehicle, realtime

the vehicle's role of the lab BlueROV2: profiles/rov-vehicle with the bridge, the serial line and the camera's encoder. 8 processes, 16 topics, 53 subscriptions; 474 messages a second published and 1406 delivered, for 120 s a run. Every system runs the same processes with the same publications and subscriptions (bench/pairs/README.md, "A vehicle's graph"); helpers are counted in the cost.

### The whole graph

| | `hangar` | `hangar-module` |
|---|---|---|
| CPU, every process and helper, % of one core | 1.92 (n=1) | 1.91 (n=1) |
| of which helpers | 0 (n=1) | 0 (n=1) |
| Memory, every process and helper, kB | 4 916 (n=1) | 5 640 (n=1) |
| of which helpers | 0 (n=1) | 0 (n=1) |
| Processes, helpers included | 8.00 (n=1) | 8.00 (n=1) |
| Latency over every delivery, median (µs) | 8.96 (n=1) | 8.96 (n=1) |
| the same, 99th percentile (µs) | 29.2 (n=1) | 29.7 (n=1) |
| the same, 99.9th percentile (µs) | 36.9 (n=1) | 37.9 (n=1) |
| the same, the largest sample of a run (µs) | 51.7 (n=1) | 96.6 (n=1) |
| Deliveries measured, a run | 168 720 (n=1) | 168 720 (n=1) |
| Deliveries missing in a subscription's counts, a run | 0 (n=1) | 0 (n=1) |
| Publications that failed, a run | 0 (n=1) | 0 (n=1) |

### Latency by topic, median (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `hangar.vehicle.system` | 128 B | 1 Hz | 4 | 15.6 (n=1) | 15.9 (n=1) |
| `hangar.vehicle.modules` | 256 B | 1 Hz | 4 | 9.98 (n=1) | 9.98 (n=1) |
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 9.47 (n=1) | 9.73 (n=1) |
| `ardusub.state` | 256 B | 10 Hz | 4 | 9.98 (n=1) | 9.98 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 6.91 (n=1) | 7.17 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 4.86 (n=1) | 5.12 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 6.27 (n=1) | 6.27 (n=1) |
| `power.battery` | 16 B | 2 Hz | 4 | 15.6 (n=1) | 15.6 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 15.9 (n=1) | 15.6 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 8.70 (n=1) | 8.70 (n=1) |
| `mux.state` | 64 B | 10 Hz | 3 | 7.17 (n=1) | 7.17 (n=1) |
| `safety.state` | 128 B | 10 Hz | 5 | 11.3 (n=1) | 11.3 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 9.98 (n=1) | 9.98 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 6.02 (n=1) | 6.02 (n=1) |
| `bridge.vehicle.link` | 512 B | 10 Hz | 3 | 3.97 (n=1) | 3.78 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 11.8 (n=1) | 12.3 (n=1) |

### Latency by topic, 99th percentile (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 26.6 (n=1) | 31.2 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 31.2 (n=1) | 31.2 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 29.7 (n=1) | 29.7 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 29.7 (n=1) | 31.7 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 25.6 (n=1) | 26.1 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 23.6 (n=1) | 23.6 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 22.0 (n=1) | 22.0 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 17.9 (n=1) | 17.9 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 20.5 (n=1) | 25.6 (n=1) |

### Latency by topic, the largest sample of a run (µs)

| topic | size | rate | subscribers | `hangar` | `hangar-module` |
|---|---|---|---|---|---|
| `hangar.vehicle.system` | 128 B | 1 Hz | 4 | 34.6 (n=1) | 34.3 (n=1) |
| `hangar.vehicle.modules` | 256 B | 1 Hz | 4 | 28.4 (n=1) | 28.3 (n=1) |
| `ardusub.manual_control` | 16 B | 50 Hz | 2 | 42.7 (n=1) | 44.3 (n=1) |
| `ardusub.state` | 256 B | 10 Hz | 4 | 51.7 (n=1) | 48.8 (n=1) |
| `nav.attitude` | 64 B | 50 Hz | 3 | 46.7 (n=1) | 43.5 (n=1) |
| `nav.imu` | 64 B | 50 Hz | 3 | 39.9 (n=1) | 41.9 (n=1) |
| `nav.depth` | 16 B | 50 Hz | 5 | 43.4 (n=1) | 61.0 (n=1) |
| `power.battery` | 16 B | 2 Hz | 4 | 39.4 (n=1) | 37.7 (n=1) |
| `thr.out` | 16 B | 50 Hz | 2 | 50.4 (n=1) | 32.1 (n=1) |
| `ctl.wrench` | 32 B | 50 Hz | 3 | 29.6 (n=1) | 96.6 (n=1) |
| `mux.state` | 64 B | 10 Hz | 3 | 26.3 (n=1) | 43.1 (n=1) |
| `safety.state` | 128 B | 10 Hz | 5 | 33.5 (n=1) | 53.4 (n=1) |
| `pilot.wrench` | 32 B | 50 Hz | 3 | 30.7 (n=1) | 24.8 (n=1) |
| `pilot.buttons` | 16 B | 50 Hz | 2 | 22.3 (n=1) | 19.9 (n=1) |
| `bridge.vehicle.link` | 512 B | 10 Hz | 3 | 42.4 (n=1) | 39.1 (n=1) |
| `video.index` | 128 B | 30 Hz | 3 | 23.6 (n=1) | 32.7 (n=1) |

A percentile is printed only where a run has the samples for it (200 for the median, 10 000 for the 99th): a topic at 1 Hz has neither in a run of a minute, and shows its largest sample only.

## Runs repeated, flagged, failed or not run

| session | round | cell | system | attempt | what | before → after |
|---|---|---|---|---|---|---|
| 2026-12-03-bbc639d8 | 0 | latency/256B/1000Hz/8sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 0 | graph/rov-vehicle/quiet | `null` | 0 | NOT RUN: not a system | – → – |
| 2026-12-03-bbc639d8 | 0 | graph/rov-vehicle/load2 | `null` | 0 | NOT RUN: not a system | – → – |
| 2026-12-03-bbc639d8 | 0 | startup/256B/1000Hz/1sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 0 | latency/256B/1000Hz/2sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 0 | graph/rov-vehicle/realtime | `null` | 0 | NOT RUN: not a system | – → – |
| 2026-12-03-bbc639d8 | 0 | latency/256B/1000Hz/4sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
| 2026-12-03-bbc639d8 | 1 | latency/256B/1000Hz/2sub/quiet | `null` | 0 | NOT RUN: one process: one subscriber, and nothing to start or rejoin | – → – |
