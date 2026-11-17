# Example: Tuning a PID

A temperature controller (a fridge, a heater, a 3D printer bed...) runs a PID loop on a
microcontroller. The goal: try several gains, compare the responses to the same setpoint step, and
put the best one in a report.

## 1. The device

The firmware prints one line per sample and accepts commands:

```text
Temp:15.21 SP:15.00 Out:12.5          <- every 50 ms
```

| Command | Effect | Reply |
|---|---|---|
| `SP:20` | setpoint to 20 °C | |
| `KP:2.5`, `KI:0.1`, `KD:0` | PID gains | |
| `CONFIG` | asks for the settings | `Config; SP:20.00, kP:2.50, kI:0.10, kD:0.00` |

See [Sending Data From Your Device](Sending-Data-From-Your-Device) for the code.

## 2. Connect and name the variables

1. **Serial** tab: the port, 115200 baud, **Connect** ([Getting Started](Getting-Started)).
2. **Plot** tab, gear button: name the 3 variables `Temp`, `Set Point` and `Out`, with units °C, °C
   and %. Put Temp and Set Point on plot P1, Out on P2 ([Plot Tab](Plot-Tab)).

## 3. Commands

In the [Commands Window](Commands-Window):

- `SP` with separator `:` and values `15,20`. Check its **film button**: sending `SP:20` starts a test.
- `KP`, `KI`, `KD` with a **text field**, to type the gains.

## 4. The stop condition

In the **Compare** tab ([Recording Tests](Recording-Tests)):

- **Constant:** `Set Point`. **Watched:** `Temp`.
- **Stop when:** Settled, **Last samples** 100 (5 s at 20 samples per second), **Within** 0.5 %,
  **1 unit =** 1 %: the test ends when Temp stays within 0.5 °C of the setpoint for 5 s.
- **Max test time:** 600 s, so a test that oscillates forever still ends.
- **Auto stable** on, time 60 s: a test that settles away from the setpoint (steady-state error) ends
  too.
- **Device settings:** Request `CONFIG`, Reply starts `Config;`. Each test then shows its gains in the
  legend.

## 5. One test by hand

1. Send `SP:15` and wait for the temperature to settle.
2. Type `KP:2` and send it, then send `SP:20` from its dropdown: the test starts.
3. When it settles, the test shows "Reached at 48.3 s". Rename it `Kp 2`.

## 6. A chain of tests, unattended

[Chains](Chains) run the rest overnight:

| Row | Commands |
|---|---|
| 1 | `KP:2 \| SP:20` |
| 2 | `KP:4 \| SP:20` |
| 3 | `KP:8 \| SP:20` |
| 4 | `KP:4 \| KI:0.2 \| SP:20` |

- **Prepare:** `SP:15`: back to the start point after each test.
- **Start when:** `abs(watch-start)<0.3`, **Held for** 30 s: waits until the temperature is back near
  15 °C and steady.
- **Test bench:** Auto save on, picture **Report**, `16:8`, 6.5 in, 300 ppi; **Notify** on
  ([Test Bench and Report Pictures](Test-Bench-and-Report-Pictures)).

Press **Chain**. Each test is saved as CSV + PNG as it ends, and a notification says when the chain is
finished.

## 7. Compare

- 2 graphs: Temp and Set Point on graph 1, Out on graph 2.
- The setpoint is drawn once, in gray; each test has its color and its gains in the legend.
- Zoom on the overshoot to compare the peaks, then on the end to compare how close each one settled.
- Each test's row shows when it settled.

## 8. The report

The best tests' report pictures are already in the test bench folder, at the right size for a page.
To make one picture with only some tests, remove the others from the graphs and press the **picture**
button. The CSV files open in Excel or Python for more analysis ([File Formats](File-Formats)).

The same workflow can be scripted with the [Command Line Tool](Command-Line-Tool).
