# Chains

A chain runs tests one after the other, unattended: for example the same setpoint step with 5
different gains, overnight.

## Rows

- **Up to 16 rows**, each making one test.
- A row's commands are separated by `|` and sent one after the other; the **last one starts the
  test**. Ex: `KP:2 | KI:0.5 | SP:20`.
- **Between:** the time between the commands of a row (up to 60 s), for devices that need time to
  apply a setting.
- Each row is sent on its connection (C1 to C4).
- Rows are added, edited, moved up and deleted in the Compare tab.

The **Chain** button runs the chain, and stops it.

## What happens between tests

1. The test of a row ends.
   - By its **condition**, its **max test time** or **Auto stable**: the chain goes on.
   - With the **Stop** button: the chain stops.
2. **Prepare:** commands that bring the setup back to its start point (ex: `SP:15`), separated by `|`.
   They are sent after each test, however it ended, and before the first one.
3. **Start when:** the chain waits until this condition holds for **Held for** seconds without a break.
   Ex: `abs(watch-start)<1` waits until the temperature is back within 1 of where the last test
   started; `watch<=15.5` waits until it is back under 15.5. Empty: no wait.
4. The next row is sent.

The Compare tab shows the progress: "Running: test 2 of 5, KP:4 | SP:20", then "Waiting before test 3
of 5: abs(watch-start)<1, true for 12.0 of 30.0 s".

## Before running

- A chain needs a way to end its tests: a valid condition, Auto stable or a max test time. Always
  set a **max test time** for unattended chains, so one bad test does not block the rest.
- There must be room for its tests (16 at most in the Compare tab): delete old tests first.
- The Start when condition must be valid; the chain refuses to start otherwise.

## When it ends

"Chain finished: 5 tests." With **Notify** on, a Windows notification says so. With **Auto save** on,
each test was saved as it ended. See [Test Bench and Report Pictures](Test-Bench-and-Report-Pictures).
