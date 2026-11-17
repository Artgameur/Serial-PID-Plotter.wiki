# Getting Started

## Download and run

1. Open the [latest release](https://github.com/Artgameur/Serial-PID-Plotter/releases/latest).
2. Download `Serial_PID_Plotter.exe` (or the zip, which adds the [command line tool](Command-Line-Tool)
   and the license files).
3. Run it. There is nothing to install, and it runs on Windows 10 and 11 (x64).

**"Windows protected your PC":** the exe is not code-signed, so Windows SmartScreen warns the first
time. Click **More info**, then **Run anyway**.

## First connection

1. Plug in the device. It must show up as a COM port (a USB VCOM / USB serial device, or a real
   serial port).
2. In the **Serial** tab, pick the port in the list (COM3, COM5...). The device's description shows
   under it, to tell the ports apart; the refresh button updates the list if the device was plugged
   in after.
3. Set the **baud rate** to what the device uses (115200 by default). The other settings (8 data bits,
   no parity, 1 stop bit) fit most devices.
4. Click **Connect**. The LED turns green, and what the device sends shows in the terminal.

If the port does not open, another program (an IDE's serial monitor, another terminal) probably has
it: close that program first. See [Troubleshooting](Troubleshooting).

## First plot

The device must print **one line of numbers per sample**:

```text
17.08 17.50 -2.38
17.11 17.50 -2.41
```

Each number becomes a variable: `Var 1`, `Var 2`, `Var 3`. Open the **Plot** tab: they are plotted
live. Labels are fine too (`Temp:17.08, SP:17.50`), the text is skipped. See
[Sending Data From Your Device](Sending-Data-From-Your-Device) for code examples.

Then open the gear button of the Plot tab to give the variables a **name**, a **unit**, a **color**,
and, if needed, a **gain** and an **offset** (see [Plot Tab](Plot-Tab)).

## Sending to the device

Type a line at the bottom of the terminal and press **Enter**. The line ending (CR+LF by default) is
added. For commands you send often, use the [Commands Window](Commands-Window).

## Next

- Record and compare tests: [Recording Tests](Recording-Tests).
- A complete example: [Example: Tuning a PID](Example-Tuning-a-PID).
- Everything is saved when you close the app and comes back at the next start. To keep several
  setups, use [profiles](Settings-Profiles-and-Display).
