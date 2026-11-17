# Serial PID Plotter

A desktop app for devices that send numbers over a serial / USB VCOM port: an Arduino, an STM32, a PID
controller, a sensor board... It shows what the device sends, plots it live, and records tests (for
example a step of a PID setpoint) to compare them side by side and save them for a report.

**Download:** [latest release](https://github.com/Artgameur/Serial-PID-Plotter/releases/latest)
(Windows 10 / 11, x64, nothing to install).

## Start here

1. [Getting Started](Getting-Started): download, first connection, first plot.
2. [Sending Data From Your Device](Sending-Data-From-Your-Device): what the device should print, with
   Arduino and C examples.
3. [Example: Tuning a PID](Example-Tuning-a-PID): the whole workflow, from the first plot to a report
   picture.

## The app, tab by tab

| Page | What it covers |
|---|---|
| [Serial Tab](Serial-Tab) | ports, baud rate, data format, auto reconnect, terminal, up to 4 devices |
| [Plot Tab](Plot-Tab) | plot windows, zoom, cursors, bars, variable names / units / gain / offset, CSV export |
| [Commands Window](Commands-Window) | saved commands sent with one click, value lists, commands that start a test |
| [Recording Tests](Recording-Tests) | the Compare tab: starting a test, what ends it, comparing tests |
| [Condition Language](Condition-Language) | custom stop conditions: operators, functions, examples |
| [Chains](Chains) | running a series of tests unattended |
| [Test Bench and Report Pictures](Test-Bench-and-Report-Pictures) | auto save, report pictures, notifications |
| [Settings, Profiles and Display](Settings-Profiles-and-Display) | profiles, import / export, language, scale, theme |

## Reference

- [File Formats](File-Formats): the CSV files and where the settings are kept.
- [Command Line Tool](Command-Line-Tool): the same engine without a window, for scripts and AI agents.
- [Troubleshooting](Troubleshooting): common problems and their fixes.
- [Building From Source](Building-From-Source): Windows build, tests, macOS / Linux (not tested).
- [Limits](Limits): the maximum number of ports, variables, tests...

The app is open source under the MIT License and built with [LVGL](https://lvgl.io).
