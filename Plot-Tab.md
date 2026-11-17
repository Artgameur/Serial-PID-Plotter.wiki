# Plot Tab

Plots the received variables live.

## Plot windows

- **Up to 8 plot windows**, each showing the variables chosen for it (plot P1 to P8).
- Windows are **moved** by dragging their title and **resized** by their corner. **Tile** arranges
  them side by side.
- Each window can show a **line chart**, a **bar graph** of the current values, or both. The split
  between the chart and the bars is dragged.

## What is shown

| Setting | Options |
|---|---|
| Length | 100, 200, 500, 1000, 2000, 5000 or 10 000 points shown. The last 10 000 samples are always kept, so a longer length shows older data at once. |
| X axis | sample number, seconds before the latest sample, or clock time |
| Y scale | automatic (follows the data), or fixed min / max |
| Marks | a line on the plot each time a command is sent, labelled with the command |

## Zoom and measure

- **Zoom:** drag along the X axis or the Y axis to zoom on that range, or pick **Zoom** and draw a box.
  The grid follows the zoom.
- **Reset:** right-click a plot to reset its zoom; the reset button resets all of them.
- **Cursors:** pick V1 / V2 (vertical) or H1 / H2 (horizontal), then drag on a plot to place them,
  to measure times and values. A button removes them.
- **Pause** freezes the plots to look at them: the samples received while paused are not added to
  the plots (a test being recorded still gets all of them). **Resume** continues with new data.
- **Clear** empties the plots.

## Variables

The gear button opens the settings of the plots and of each of the 32 variables:

| Setting | What it does |
|---|---|
| Name | shown in the legend, the CSV files and the [conditions](Condition-Language) (ex: `Temp`) |
| Unit | presets (°C, °F, %, V, mV, A, mA, W, Hz, rpm, s, ms, m, mm, kg, g, N, Pa, bar) or typed |
| Color | default, or one of 16 colors |
| Thickness | line width |
| Gain, offset | plotted value = received value x gain + offset. The gain can be a number (`2.5`) or a division (`/4`). |
| Show in | which plot windows show this variable |

Example: a device sends a temperature in tenths of a degree (`171` for 17.1 °C). Set the gain to
`/10` and the unit to °C.

## Export

The export button writes everything the plots keep (up to 10 000 samples, every variable, with gain
and offset applied) to a CSV file. See [File Formats](File-Formats). To keep a longer recording, use
a [test](Recording-Tests): it records up to 1 000 000 samples.

## Commands window

The Commands window floats over the Plot tab. See [Commands Window](Commands-Window).
