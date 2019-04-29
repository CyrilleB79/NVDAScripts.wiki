This page is a FAQ on NVDA scripting.

## How do I know which script is associated to a gesture (shortcut)?
Example: you want to which script is associated to NVDA+T shortcut.
* Logging level should be set to "Debug"
* Press NVDA+1 to enter input help mode
* Press the shortcut you want to know the associated script, thus press NVDA+T
* Press NVDA+1 to exit input help mode
* Press NVDA+F1 to open NVDA log viewer.
* In the last lines of the log, you should find the line that gives you the answer:
`Input help: gesture kb(desktop):NVDA+t, bound to script title on globalCommands.GlobalCommands`


