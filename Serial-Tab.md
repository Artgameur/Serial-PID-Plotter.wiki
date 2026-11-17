# Serial Tab

Connects to the devices and shows what they send.

## Connections

- **Connections:** 1 to 4 devices at once. Each one has its own port and settings, chosen with the
  connection selector (C1 to C4). They share the 32 variables: with N connections, each one plots
  32 / N of them (with 2: C1 is Var 1-16, C2 is Var 17-32).
- **Status LED:** green when connected, amber when waiting to reconnect.
- The connection settings can be hidden to give the terminal more room.

## Port settings

| Setting | Options |
|---|---|
| Port | the serial ports found; the selected port's description shows under the list; refresh button to update the list |
| Baud rate | presets from 9600 to 2 000 000, or any value typed |
| Data bits | 8, 7, 6, 5 |
| Parity | none, odd, even, mark, space |
| Stop bits | 1, 1.5, 2 (1.5 stop bits needs 5 data bits; 2 stop bits needs 6 to 8) |
| Auto reconnect | reopens the port when the device comes back |

**Auto reconnect** covers a device that is unplugged, reset, or not plugged in yet when the app
starts: the app waits for the port and reconnects by itself. The terminal shows "waiting to
reconnect" meanwhile.

## Data format

| Setting | What it does |
|---|---|
| Separator | character between the values of a received line: Auto (space, comma, semicolon, colon, tab), or one of them |
| Variables | values plotted per line: Auto (as many as received) or a fixed number |
| Line ending | added at the end of each line you send: none, LF, CR, CR+LF |

See [Sending Data From Your Device](Sending-Data-From-Your-Device) for the line format.

## Terminal

- Shows what the device sends as **text**, **hex** or **decimal** bytes.
- Type a line at the bottom and press **Enter** to send it (to the connection shown).
- **Clear** empties the terminal.
- The app writes its own messages in brackets: `[Connected to COM5 115200 8N1]`, `[Disconnected]`,
  `[COM5 disconnected, waiting to reconnect]`, `[Send failed]`...

## Receiving without losing data

Each port has its own reader that takes the data as soon as Windows delivers it, stamps it with its
arrival time, and keeps it in a 4 MB queue until the app shows it. Nothing is dropped:

- If the app falls behind (a very fast device and a busy PC), it pauses reading; the data waits in
  the device driver and the device may be held back. The terminal says
  `[COM5: receive queue full, reading paused ... ms (data kept ...)]`.
- When the queue gets full, the terminal warns how much is waiting.
- If Windows reports received data lost before the app could read it, or framing / parity errors
  (usually a wrong baud rate or data format), the terminal says so.
