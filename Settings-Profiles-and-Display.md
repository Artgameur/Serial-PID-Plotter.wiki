# Settings, Profiles and Display

The gear button at the top right opens the app's settings.

## Everything is saved

Ports and line format, variables (names, units, colors, gains), plot windows and their layout,
commands, test settings, chains and the test bench: all of it is saved and comes back at the next
start. The settings are kept in `%APPDATA%\SerialDashboard\settings.ini`.

## Profiles

A profile keeps a whole setup under a name, to switch between projects (a fridge, a motor, a
heater...).

- **Save as:** saves the current setup under a name (letters, digits, space, `-`, `_`, `.`).
- **Load:** loads a profile. The app restarts to apply it.
- **Delete:** deletes the selected profile.

The display settings (scale, frame rate, theme, colors, language) belong to the app, not to profiles.

## Export and import

To share a setup or move it to another PC:

- **Export** writes, to a file of your choice, either the **whole setup** (like a profile: port,
  variables, plots, commands, tests) or only the **plot layout** (the plots, their windows and which
  variables they show).
- **Import** reads such a file. The app restarts to use it.

## Display

| Setting | Options |
|---|---|
| Language | English, French (applies at the next start; **Restart now** button) |
| UI scale | 75 %, 100 %, 125 %, 150 %, 175 %, 200 % (applies at the next start) |
| Max frame rate | 15, 30, 60 or 120 fps |
| Theme | light or dark |
| Accent color | blue, teal, green, orange, red, purple, pink |

The window icon and title bar follow the theme and the accent color.

A lower frame rate uses less CPU; the data is received and recorded the same way whatever the frame
rate.

## Help

The **Help** button explains each tab in the app. **About** shows the author and the license.
