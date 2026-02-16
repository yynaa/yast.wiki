# Contributing

*last updated for `yast` 0.1.0, `yasle` 0.1.0, `yast-core` 0.1.0, `yast-windows` 0.1.0*

## General architecture and rationale

### `yast-core`

`yast-core` contains most of the code, whether it be Lua contexts, Layout logic, or default components/libs initialization.  
The rationale behind `yast-core` isn't that it needs to be used by other programs (else it would be published) but rather that all of YASX uses it.

### `yast`

`yast` is the main timer app.

### `yasle`

`yasle` is the main layout editor app.

### `yast-windows`

`yast-windows` is the crate responsible for making hotkeys work correctly on Windows.

Long story short:
- all global hotkey libraries use a different thread to capture inputs, since this works fine for Linux and Mac
- Windows, whether it be through low-level hooks or other libs, fails to capture hotkeys when the current window is focused
- Windows only captures low-level keyboard events from other *processes*, which makes this problem very hard to solve through a single lib crate
- therefore, YASX apps must translate their own kb events (in this case, Iced kb events)
