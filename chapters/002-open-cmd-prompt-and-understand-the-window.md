# 002. Open Command Prompt and Understand the Window

## What you will learn

Open CMD in several ways, recognize the current drive and folder, identify an elevated window, and close a session safely.

## Opening CMD

On Windows, press Win+R, type cmd, then press Enter. You can also open Start, search for Command Prompt, and select it. A terminal app may host CMD too: choose Command Prompt as the profile or type cmd at its prompt. The host window and shell are different things; Windows Terminal is an app that can run CMD, PowerShell, or other shells.

The prompt shows where relative commands begin. For example:

~~~text
C:\Users\Asha>
~~~

This means the working directory is C:\Users\Asha on drive C. Check it with:

~~~bat
cd
echo %CD%
~~~

%CD% is a CMD environment variable expanded by the shell. Batch files have additional percent-sign rules, covered later.

## Start CMD in a specific location

In File Explorer, use the address bar to type cmd and press Enter. CMD opens in the current folder. This is convenient, but inspect the prompt before using relative paths. You can also launch CMD from an existing CMD window:

~~~bat
cmd
cmd /k
cmd /c echo This command runs and the child shell exits
~~~

Running cmd starts a child session. Type exit to return to the parent. /k runs a command and keeps the child window open; /c runs a command and then exits. Quote a command string if it contains spaces or shell operators.

## Normal versus administrator window

An administrator window runs with elevated privileges. Use it only when the task truly requires it and you understand the command. A title such as “Administrator: Command Prompt” usually indicates elevation. Do not assume elevation is needed for ordinary navigation, reading files, or practising batch syntax. A permission error is a reason to understand the access requirement, not to blindly rerun everything as administrator.

## Closing correctly

Type exit and press Enter to close the current CMD session. If CMD is inside a terminal host, this may close only the shell tab or return to the host. Ctrl+C interrupts many running commands; it is not a universal undo button and cannot reverse a file operation that already completed.

## Practice

1. Open CMD and write down the prompt path.
2. Run cd and compare its output with the prompt.
3. Run cmd, then exit. Notice that you return to the previous shell.
4. Open a normal CMD window and identify whether its title says Administrator.

### Answers

1. The prompt includes the current drive and directory, such as C:\Users\Asha.
2. They should identify the same working directory.
3. The first exit closes the child CMD session; the parent remains.
4. A normal window does not have the Administrator title. Do not elevate just for practice.

## Challenge: A child shell that prints its location

From CMD, run a child shell that prints its current directory and remains open.

### Sample answer

~~~bat
cmd /k cd
~~~

The child CMD displays its working folder and stays open. Type exit to return.

## Remember

- CMD can run in its own console window or inside a terminal host.
- Inspect the prompt before using relative paths.
- Elevated privileges increase the impact of mistakes.
- exit closes the current shell; Ctrl+C interrupts but does not undo completed work.

## References

- [Microsoft Learn: cmd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmd)
- [Microsoft Learn: Command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)