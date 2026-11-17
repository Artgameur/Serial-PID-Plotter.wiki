# File Formats

## CSV files

Written by the Plot tab's export, by **Save** on a test, and by the test bench's auto save. They open
in Excel, LibreOffice, Python (pandas), MATLAB..., and back in the Compare tab (**Open tests**).

- UTF-8 with a BOM (so Excel shows unit symbols like °C), comma separated, `.` for decimals.
- Columns: sample number, date and time, seconds since the first row, then one per variable, named
  `Name [unit]`. The values are the displayed ones: gain and offset applied.
- A missing value is an empty cell.
- A saved test ends with two rows: `#settings` (the device's reply, see
  [device settings](Recording-Tests#device-settings-in-the-legend)) and `#commands` (the commands that
  started it, separated by `|`).

```text
Sample,Date time,Time (s),Temp [°C],Set Point [°C],Out [%]
0,2026-11-16 14:03:15.120,0.000,15.2,20,100
1,2026-11-16 14:03:15.170,0.050,15.21,20,100
2,2026-11-16 14:03:15.220,0.100,15.23,20,
#settings,"SP:20.00, kP:2.00"
#commands,"KP:2|SP:20"
```

The Plot tab's export is named `plot_<date>_<time>.csv` by default; the test bench names its files
`<date>_<time>_<test name>.csv`.

### Reading a CSV in Python

```python
import pandas as pd

df = pd.read_csv("20261116_140315_Kp 2.csv", comment="#", encoding="utf-8-sig")
df.plot(x="Time (s)", y=["Temp [°C]", "Set Point [°C]"])
```

## Settings files

- App settings: `%APPDATA%\SerialDashboard\settings.ini`.
- Profiles: `%APPDATA%\SerialDashboard\profiles\<name>.ini`.
- Exported setups and plot layouts: wherever you save them.

These are text files (`key=value`), but edit them with the app: an exported file starts with a header
(`# Serial Dashboard setup` or `# Serial Dashboard plot layout`) that the import checks.
