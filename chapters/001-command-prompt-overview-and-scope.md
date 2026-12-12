# 001. Command Prompt: What It Is and When to Use It

## Goals

After this chapter, you can explain what Command Prompt is, distinguish it from PowerShell, identify when a command is interactive or belongs in a batch file, and practise in a safe workspace.

## 1. What is Command Prompt?

Command Prompt is the Windows command-line program commonly started as cmd.exe. You type a command, press Enter, and Windows runs it. A command can show information, move between folders, manage files, or launch another program. A batch file is a text file ending in .bat or .cmd that stores multiple commands for CMD to run in sequence.

CMD is useful when you need a quick repeatable task, when instructions specifically provide CMD commands, or when you are learning older Windows administration tools. For modern scripting, PowerShell often offers richer objects and safer structured operations. They are separate shells with different syntax: a CMD command is not automatically a PowerShell command.

## 2. Read the prompt before typing

A normal prompt often ends with a greater-than sign:

~~~text
C:\Users\Asha>
~~~

The text before the sign tells you the current drive and working folder. CMD interprets relative paths from that folder. The prompt is not part of the command: type only what follows it.

Useful first commands:

~~~bat
ver
cd
echo Hello from CMD
~~~

The ver command displays a Windows version string. cd with no arguments displays the current directory. echo prints text. These examples only display information; they do not modify files.

## 3. Interactive command versus batch script

At the prompt, run one command at a time. To create a repeatable script, put commands in a plain-text file and save it as hello.cmd:

~~~bat
@echo off
echo Hello from a batch file.
echo The current folder is:
cd
pause
~~~

@echo off hides each command as it runs, so the output is easier to read. pause waits for a key press. Run the script by changing to its folder and typing hello.cmd, or by entering its full path. If Windows opens it in an editor, check that the extension is actually .cmd and not .cmd.txt.

A line typed in the interactive shell can behave differently from the same line in a batch file. For example, inside a batch file use %%A as a FOR variable; at the interactive prompt the form is %A. Later chapters explain this carefully.

## 4. Quoting and command boundaries

Spaces separate arguments unless a path is quoted. If a folder is named My Practice, this is safe:

~~~bat
dir "C:\My Practice"
~~~

Without quotes, CMD may treat C:\My and Practice as separate arguments. Quotes group the path as one argument. Do not quote the prompt itself.

CMD also gives special meaning to characters such as &, |, <, and >. They connect commands or redirect data. Treat copied commands as instructions, not as harmless text, especially if they include deletion, redirection, or administrator actions.

## 5. A safe first practice

Create a scratch folder using File Explorer, for example C:\Users\Asha\cmd-practice. In CMD, inspect it with cd and dir. You can also make a harmless text file:

~~~bat
echo First practice line> notes.txt
type notes.txt
~~~

The first line writes a file in the current directory; the second displays it. Do not practise in Windows, Documents, or a project folder containing important work. Later, when learning cleanup commands, create disposable sample files and verify every path before changing or deleting anything.

## Common beginner mistakes

- Typing C:\Users\Asha> as part of the command. That is the prompt, not input.
- Assuming CMD and PowerShell use the same commands and variables.
- Running a relative path from an unexpected current folder.
- Saving a batch script as script.cmd.txt because file extensions are hidden.
- Pasting a command without understanding its paths, redirection, or destructive effects.

## Exercises

Try each question first; answers follow.

1. What program provides the traditional Windows Command Prompt?
2. In C:\Work\Demo>, what part should you type after the prompt?
3. Which command displays the current directory?
4. Why should a path containing spaces be quoted?
5. Is PowerShell just another name for CMD?

### Answers

1. cmd.exe.
2. Type only the command, for example cd; do not type the prompt characters.
3. cd with no arguments.
4. Quotes keep the full path together as one argument.
5. No. They are separate shells and have different syntax, even though some commands look similar.

## Challenge: Make a greeting script

Create greet.cmd in the scratch folder. It should hide command echo, print a greeting, show the current directory, and wait before the window closes.

### Sample answer

~~~bat
@echo off
echo Welcome to CMD practice!
echo You are working in:
cd
pause
~~~

Run it from the scratch folder. Confirm the displayed directory is the folder you expect.

## Key ideas

- CMD runs commands through cmd.exe; batch files automate a sequence.
- The prompt shows context; it is not part of the command.
- Paths with spaces should be quoted.
- Practise in a scratch folder and understand a command before running it.

## References

- [Microsoft Learn: Command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)
- [Microsoft Learn: Windows commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn: cmd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmd)