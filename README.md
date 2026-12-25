# SortLab · Ladder logic box sorter

A virtual conveyor sorts short cartons straight to **lane A** and pushes tall cartons sideways to **lane B**. The project includes a 90-rung IEC 61131-3 Ladder Diagram (LD) controller, a browser HMI, a deterministic plant model and an optional local Factory I/O bridge.

**[Open the ladder drawing](docs/SortLab-Ladder.pdf)** · [Editable PLCopen XML](plc/Sorter.xml) · [Editor and scan guide](docs/ladder.md)

In the download package, open `SortLab-Ladder.html` in a browser. Press **Start**, choose **Measure and track** and watch timer 015 while the first tall carton travels. Use **Overview** to see the conveyor.

![Live ladder logic showing the travel timer](docs/ladder.png)

**Run from source.** From a source checkout, start a local server with Python 3 and open [the ladder monitor](http://127.0.0.1:8080/#ladder).

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Alternatively, run `node tools/offline.mjs` with Node.js 22+ and open `build/SortLab-Ladder.html`. The dashboard runs locally with no accounts, package installation or network services.

![SortLab dashboard paused during a tall-carton cycle](docs/dashboard.png)

## Run a trial

1. Press **Start**. Auto feed alternates heights. For a single carton, switch off Auto feed, select a height and press **Feed** after starting.
2. In **Ladder logic**, pause after the Low beam clears. High has already switched off, yet the Tall latch still holds the classification. Step by 10 ms to inspect the timer, feedback and [signal history](docs/signals.png) in the I/O monitor.
3. Select **Overview → Fault injection → Exit B stuck off** before a tall carton enters. Front and Home still operate. Expect F16 and no increase in lane B. Wait for standstill, clear the virtual line and overrides, press **Reset**, then **Start**. Use **New session** to discard the counters and trace.
4. Under **Test bench**, run all 21 independent cases and download a CSV. Changing a test never changes the running cell. The main simulation continues unless paused.

## Why the stored class matters

At 0.50 m/s a 300 mm carton blocks Low for 600 ms. The trip to the pusher takes 3,000 ms. On the first rising edge the controller enters Travel, keeps its timer enabled and remembers any High reading while Low is active. The class is final once Low clears.

```text
                         Short → Pass → ExitA detected and cleared ─────┐
Idle → Ready → Travel ──┤                                              ├→ Ready
                         Tall  → Check → Extend → Return + ExitB ──────┘
Active cycle interrupted → Fault → recover the line → Reset → Idle
```

The pusher centre is 1.35 m after the sensor. At detection the carton centre is 0.15 m behind the leading edge. Set the timer to **(1.50 m − stopping distance) / belt speed**. Under **Adjust**, try 0.60 m/s with a 3.00 s preset. The carton overshoots by 300 mm and F10 inhibits the stroke. Apply 2.50 s and repeat. At rest the leading edge must be in the interval [1.45 m, 1.55 m), with a fresh Near detection.

## Project map

| Goal | Entry point |
| --- | --- |
| Inspect the PLC | [PLCopen LD program and mapped task](plc/Sorter.xml), [Beremiz and MatIEC build](docs/native.md) |
| Run the compiled PLC against the plant | [Closed-loop trial](tools/closed-loop.mjs) and [verification steps](docs/verification.md) |
| Change the browser simulation | [Ladder interpreter](web/controller.mjs), [plant](web/plant.mjs), [HMI](web/app.mjs) and [scenario definitions](web/scenarios.mjs) |
| Diagnose a fault | [First-cause codes and model assumptions](docs/verification.md#fault-codes) |
| Inspect the test results | [21 acceptance trials](docs/results.md) and [compiled PLC trace](docs/closed-loop.csv) |
| Build a matching virtual station | [Factory I/O layout and I/O map](docs/factory-io.md), [local Modbus adapter](docs/bridge.md) |
| Check the design choices | [Source review](docs/references.md) |

## Verification and scope

Run `node --test tests/*.test.mjs` with Node.js 22+ for the controller, plant and mock Modbus tests. The [verification guide](docs/verification.md) covers the browser and compiled PLC checks.

The browser and optional bridge interpret the network data extracted from the ladder. The native test harness compiles the PLCopen ladder independently and exercises the mapped task directly. Both use normalized inputs and a 10 ms scan. This project meters one carton at a time. A missing High signal can silently misclassify a tall carton. The simulator knows the intended height for scoring, while the controller only receives sensor values.

This is a training simulation. The Factory I/O scene must be assembled in the licensed application. No vendor scene, TIA project or safety-rated machine control is included. Never use these programs to operate physical equipment.
