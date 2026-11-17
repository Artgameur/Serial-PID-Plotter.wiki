# Sending Data From Your Device

## The line format

The device prints **one line per sample**, ending with a line break (`\n` or `\r\n`). Each number
on the line is a variable, in order: the first number is `Var 1`, the second `Var 2`...

All of these work:

```text
17.08 17.50 -2.38
17.08,17.50,-2.38
17.08;17.50;-2.38
Temp:17.08, SP:17.50, Out:-2.38
T=17.08 SP=17.50 OUT=-2.38
```

- **Separators:** with **Auto** (Serial tab, Data format), spaces, commas, semicolons, colons and
  tabs all separate values. Pick one separator if your values contain another of these characters.
- **Text is skipped:** labels like `Temp:` or `SP=` are not variables, so you can keep readable
  output.
- **Numbers:** integers or decimals with a `.` (`-2.38`, `1e-3`).
- **Up to 32 values** per line (all connections together), and up to 1024 characters per line.
- **Variables per line:** Auto plots as many as received; a fixed number ignores the extra ones.

## How fast

Each line is a sample, stamped with the time it arrived. Rates from a few lines per second to
several hundred are fine; the plots keep the last 10 000 samples, and a recorded test up to
1 000 000. The app never drops received data: if it falls behind, it pauses reading and says so in
the terminal.

## Arduino example

```cpp
void setup() {
  Serial.begin(115200);
}

void loop() {
  float temp     = readTemperature();
  float setpoint = currentSetpoint;
  float output   = pidOutput;

  Serial.print("Temp:");  Serial.print(temp, 2);
  Serial.print(" SP:");   Serial.print(setpoint, 2);
  Serial.print(" Out:");  Serial.println(output, 2);   // println ends the line

  delay(50);                                           // 20 samples per second
}
```

## C example (STM32, ESP32, any printf)

```c
printf("%.2f %.2f %.2f\r\n", temp, setpoint, output);
```

## Commands and replies

The device can also receive commands (`SP:20`, `KP:2.5`...) and reply to them. Two features keep
replies out of the plots:

- **Echo of a command:** some devices echo what they receive. If the echo has no line break, it
  merges with the next data line (`SP:17` + `13.07 ...` gives `SP:1713.07 ...`, a false spike). The
  app removes the echo from the lines received within 2 s of sending.
- **Replies are not data:** a line with a different number of text fields than the data lines (for
  example `Config; KP:2.5 KI:0.1`) is shown in the terminal but not plotted. If the new format
  repeats 3 times, the app takes it as the new data format.

To store the device's settings with each test (and show them in the legend), see
[Device settings in Recording Tests](Recording-Tests#device-settings-in-the-legend).

## Several devices

Up to 4 devices can be connected at once (Serial tab, **Connections**). They share the 32 variables:
with 2 connections, the first plots Var 1-16 and the second Var 17-32. See [Serial Tab](Serial-Tab).
