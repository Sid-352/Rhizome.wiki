# Creating Macros

The macro engine allows you to chain multiple commands together to automate tasks.

### How it Works
A macro is a simple script that the server executes one line at a time. To create a macro, select `Macros` as the "Action Type" in the Command Editor and type your script into the text box.

### Available Commands

| Command | Argument                                 | Example                               | Description                                                      |
| :-------- | :--------------------------------------- | :------------------------------------ | :--------------------------------------------------------------- |
| `TYPE`    | A string of text                         | `TYPE Hello World`                    | Types the provided text.                                         |
| `PRESS`   | A single key name                        | `PRESS enter`                         | Presses and releases a single key.                               |
| `COMBO`   | Multiple key names separated by `+`      | `COMBO ctrl+shift+esc`                | Presses multiple keys at once, then releases them.               |
| `WAIT`    | A number (seconds, can be a decimal)     | `WAIT 0.5`                            | Pauses the macro for the specified duration.                     |

### Special Key Names
For the `PRESS` and `COMBO` commands, you can use special key names for non-character keys. The `pynput` library uses `cmd` as a universal name for the **Windows Key** on Windows, the **Super key** on Linux and the **Command Key** on macOS.

Common special keys: `enter`, `space`, `tab`, `esc`, `shift`, `ctrl`, `alt`, `cmd`, `f1` through `f12`.

### Example Macro: Open a Program and Run a Command
```bash
COMBO cmd+r
WAIT 0.5
TYPE cmd
PRESS enter
WAIT 1
TYPE ipconfig
PRESS enter
```