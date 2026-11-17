# Recording Tests

The **Compare** tab records tests and overlays them, to compare them: for example the response of a
temperature controller to a setpoint step, with different PID gains. See
[Example: Tuning a PID](Example-Tuning-a-PID) for a complete workflow.

## Starting a test

A test records every variable from its start until it ends. It starts when:

- you send a command whose **film button** is checked ([Commands Window](Commands-Window)), for
  example `SP:20`: the test starts as the command is sent;
- a [chain](Chains) sends the commands of its next row;
- you press the **film button of the Compare tab**: it records without sending anything (the test is
  named `Manual`).

The **download button** of the Compare tab adds the data currently kept by the plots as a test,
after the fact.

A new test is named after its command and the time (ex: `SP:20 14:03:15`). Rename it with what
changed (ex: `Kp 2`): the name is used in the legend and the file names.

Data is received at the device's rate: a test records every line, even while the plots are paused.

## What ends a test

A test ends by itself on the first of these that happens, or with the Stop button:

| Stop | Ends when | Shown on the test |
|---|---|---|
| **Settled** | the **Watched** variable stays within the tolerance of the **Constant** for the **last N samples** | "Reached at 42.3 s, 846 samples": when it entered the band for good |
| **Custom condition** | a condition you write is true ([Condition Language](Condition-Language)) | condition met |
| **Max test time** | the test lasted this long (0 = no limit) | "Not stable after 300.0 s" |
| **Auto stable** (optional) | the watched variable stopped changing, even far from the constant | "Stable at 19.82 from 38.1 s" |
| Stop button | you pressed it | stopped |
| Full | 1 000 000 samples recorded | memory full |

### Settled

The usual stop for a controller: the temperature (watched) reached the setpoint (constant) and stays
there.

| Setting | Meaning | Handle in conditions |
|---|---|---|
| Constant | the variable that is the same in every test, like the setpoint; drawn once, in gray | `ref` |
| Watched | the variable that must reach it, like the temperature | `watch` |
| Last samples | N samples in a row must be within the tolerance | `N` |
| Within | the tolerance around the constant, in percent | |
| 1 unit = | how many percent one unit of the variable is | |

The tolerance in units is **Within / (1 unit =)**, shown as `band` in conditions. Example: 1 °C = 1 %
and Within 0.5 % gives a band of 0.5 °C. The note under the settings repeats the rule in words, for
example "Ends when Temp stays within 0.5 of Set Point for 250 samples."

The "settled at" time is the first of the N samples: where the variable entered the band and stayed.

### Custom condition

Any expression on the variables, like `held(abs(Temp - 17) <= 0.1, 250)` or `t > 60`. It is checked
on every sample. Errors are shown with their position. See [Condition Language](Condition-Language).

### Max test time

A safety limit, in seconds: a test that never settles (an oscillation, a wrong setpoint) ends as **not
stable**. It is checked even if the device stops sending. A [chain](Chains) goes on to its next test.

### Auto stable

Ends a test whose watched variable **stopped changing**, even far from the constant (for example a
controller stuck with a steady-state error).

- **Time:** the window over which the 3 highest and 3 lowest peaks of the variable must be within the
  tolerance. Use more than the slowest part of the response.
- **Smooth:** the variable is averaged over this time first: longer than the noise, less than half the
  period of the oscillations that must keep the test going.

An oscillation keeps its peaks apart, so it never counts as stable.

When the condition and Auto stable become true on the same sample, the condition wins.

## Device settings in the legend

The app can ask the device for its settings when each test starts, and keep them with the test:

- **Request:** the command that asks for them (ex: `CONFIG`).
- **Reply starts:** the text at the start of the reply lines (ex: `Config;`). Those lines are the
  test's settings, not data.

The reply is saved with the test and its CSV file. The legend shows the settings the test's commands
changed: after `KP:10|SP:17`, a reply `SP:17.00, kP:10.00, kI:0.00` shows as `SP:17.00, kP:10.00`.

## Comparing

- **Up to 16 tests**, recorded or opened from CSV files.
- **1 to 4 graphs.** The number buttons of each test and each variable choose the graphs they are
  on; each graph shows up to 4 variables.
- The **constant** is drawn once, in gray. If it differs between tests, the app says so and draws the
  longest test's.
- **Zoom** by dragging on a graph; right-click or the reset button to go back.
- The **legend** can be dragged out of the way.
- Each test can be **renamed**, **saved** to a CSV file, or **deleted**. **Open tests** loads CSV files
  saved by the app (or exported from the Plot tab).
- The **picture** button saves the graphs as a PNG in the test bench folder. To save every test
  automatically, see [Test Bench and Report Pictures](Test-Bench-and-Report-Pictures).
