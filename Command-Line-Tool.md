# Command Line Tool

`serial_dashboard_cli.exe` runs the app's engine without a window, for scripts and AI agents. It is in
the `cli\` folder of the release zip, next to `AGENT.md`, its full reference
([agent/AGENT.md](https://github.com/Artgameur/Serial-PID-Plotter/blob/performance/agent/AGENT.md)).

- It uses the app's saved settings (variable names, line format, stop conditions, chains, test bench)
  **without changing them**.
- Every command prints one JSON object, with `"ok"`.
- Windows x64 only, one file, nothing to install.

## Example

```bat
serial_dashboard_cli ports                         & rem find the port, ex: COM5
serial_dashboard_cli start --connect COM5          & rem session in the background
serial_dashboard_cli status                        & rem variables and their latest values
serial_dashboard_cli send "CONFIG" --until "Config;" --wait 2
serial_dashboard_cli send "SP:17" --test           & rem sends it and records a test
serial_dashboard_cli wait --timeout 300            & rem until the test ends
serial_dashboard_cli export --out C:\results\sp17.csv
serial_dashboard_cli picture --out C:\results\sp17.png --graph "Temp,Set Point" --constant "Set Point"
serial_dashboard_cli stop
```

## What it can do

| Group | Commands |
|---|---|
| Session | `start`, `status`, `stop`, `connect`, `disconnect` |
| Send and read | `send` (with `--wait` / `--until` to read the reply, `--test` to start a test), `read`, `messages` |
| Tests | `test-start`, `test-stop`, `wait`, `tests`, `tests-clear`, `export`, `picture` |
| Chains | `chain-set`, `chain-run`, `chain-stop` |
| Settings | `get`, `set` (for this session only) |
| Saved CSV files | `--list` and `--out` make pictures from CSV files, without a session |

## Rules

- **The port is exclusive:** the app and the tool cannot use the same port at once. Disconnect the
  app first.
- **Commands act on real hardware:** `send`, `test-start`, `chain-run` and Prepare commands change
  the device.
- **Always `stop` the session** when done. It also stops by itself after 60 minutes without a command
  (`--idle`), unless a test is running.
