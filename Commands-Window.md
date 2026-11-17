# Commands Window

Keeps the commands you send often, up to 32. Each one is sent with one click. The window floats over
the Plot tab; it can be moved, resized and hidden.

## Kinds of commands

| Kind | Example | Sent |
|---|---|---|
| Command alone | `RESET` | `RESET` |
| Command + value | command `SP`, separator `:`, value `20` | `SP:20` |
| Several values | command `SP`, separator `:`, values `15,20,25` | the value chosen in a dropdown on the row: `SP:15`, `SP:20` or `SP:25` |
| Text field | command `KP`, separator `:`, text field on | the value typed on the row: `KP:2.5` |

The line ending of the Serial tab is added to each command.

## Options of a command

- **Connection:** the connection it is sent on (C1 to C4).
- **Film button (starts a test):** sending this command also starts recording a test in the Compare
  tab. This is how a setpoint step becomes a recorded test. See [Recording Tests](Recording-Tests).

## Editing

- **Add** a command with the + button; **edit** or **delete** it from its row.
- **Reorder** by dragging the handle at the left of a row.
- Commands are saved with the settings and in [profiles](Settings-Profiles-and-Display).

Each sent command can also leave a **mark** on the plots (Plot tab setting), to see when it was sent.
