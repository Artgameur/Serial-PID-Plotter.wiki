# Troubleshooting

## "Windows protected your PC"

The exe is not code-signed, so SmartScreen warns the first time. Click **More info**, then **Run
anyway**.

## The port is not in the list

- Click the refresh button next to the port list.
- Check the device is powered and the cable carries data (some USB cables only charge).
- Check Windows sees it: Device Manager > Ports (COM & LPT). A missing driver shows as an unknown
  device.
- The message "No port found: plug in a VCOM / USB serial device." means Windows has no serial port
  at all.

## "Cannot open COM5. Is it used by another program?"

Only one program can use a port at a time. Close the other one: an IDE's serial monitor (Arduino,
STM32CubeIDE, PlatformIO), PuTTY, another copy of the app, or the [command line tool](Command-Line-Tool)
(`serial_dashboard_cli stop`). "COM5 is already used by C2" means another connection of the app has
it.

## Nothing is plotted

- **Garbage in the terminal** (random characters): wrong baud rate or data format. The terminal may
  also report framing / parity errors.
- **Text arrives but no plot:** the lines must contain numbers ("Waiting for lines of numbers" is
  shown until then). Check the **Separator** (Auto works for most) and that each sample ends with a
  line break. See [Sending Data From Your Device](Sending-Data-From-Your-Device).
- **Some variables missing:** check **Variables per line** (Auto, or high enough), and the **Show in**
  setting of the variables ([Plot Tab](Plot-Tab)).
- **The plots are paused:** press resume.

## Spikes when sending a command

The device echoes the command without a line break, so it merges with the next data line. The app
removes such echoes within 2 s of sending; if the device echoes later, make it send a line break
after the echo, or not echo.

## A test never ends

- **Settled** needs the Constant and Watched variables chosen, a tolerance above the noise, and N
  samples that fit in the time it stays in the band. The note under the settings says what is
  missing.
- A **custom condition** with an error shows the error under it; a condition on a missing value is
  false.
- Set a **Max test time** so it always ends, and **Auto stable** for responses that settle away from
  the goal. See [Recording Tests](Recording-Tests).

## "Test not recorded"

- "16 tests at most": delete tests in the Compare tab first.
- "no variable received yet": the device must send data before a test can start.

## The receive queue warnings

`[COM5: 80% of the receive queue waiting]` or `[... reading paused ...]`: the device sends faster
than the PC shows it. No data is lost, but the plots lag. Lower the **Max frame rate** or the plot
**Length**, close other heavy programs, or make the device send less often. See
[Serial Tab](Serial-Tab#receiving-without-losing-data).

## The settings are wrong after an update or import

Settings are in `%APPDATA%\SerialDashboard`. To start from scratch, close the app and rename that
folder; to go back, load a [profile](Settings-Profiles-and-Display) or import an exported setup.
