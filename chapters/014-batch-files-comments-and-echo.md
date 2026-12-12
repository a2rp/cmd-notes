# 014. Batch Files, Comments, and ECHO

## What a batch file does

A batch file stores CMD commands in a text file ending in .bat or .cmd. Windows runs the lines in order. Use a plain-text editor, save the file with the intended extension, and verify that it did not become script.cmd.txt because extensions were hidden.

Create hello.cmd:

~~~bat
@echo off
echo Hello from my first batch file.
echo The current folder is:
cd
pause
~~~

Run it from a CMD window in that folder by typing hello.cmd. pause waits for a key so a double-clicked window does not close immediately. Remove pause when a script is intended for automation or scheduled execution.

## ECHO and command display

By default, batch files show each command before its output. @echo off turns that display off for the rest of the file, making output easier to read. The @ prefix hides the current line as well. echo text displays text.

To print an empty line, a common robust idiom is echo(:

~~~bat
@echo off
echo First section
echo(
echo Second section
~~~

Do not accidentally use echo off at a prompt and wonder why commands disappear; type echo on to restore command display for that session.

## Comments

Use REM for comments:

~~~bat
@echo off
rem This line explains the next command.
echo Starting the task
~~~

A double-colon line is often used as a label-like comment, but it is not a formal comment syntax and can behave unexpectedly in some contexts. Prefer REM for clear comments, especially around parentheses and labels.

## Batch versus interactive syntax

Some syntax changes inside batch files. For example, FOR variables use %%A in a batch file and %A at the interactive prompt. Percent expansion also has batch-specific rules. Do not paste a batch line into the prompt without checking its context.

## A reliable script structure

- Start with @echo off so output is readable.
- Add a comment explaining purpose and assumptions.
- Use explicit paths or verify the current directory.
- Show useful status messages.
- Keep pause for interactive demonstrations only.
- Test the script in a scratch folder before using valuable data.

## Exercises

1. Which extensions are common for batch scripts?
2. What does @echo off change?
3. How do you write a basic comment?
4. Why might a double-clicked script close before you can read output?
5. What is the FOR variable form in a batch file?

### Answers

1. .bat and .cmd.
2. It stops CMD from displaying each command line as it runs.
3. Start a line with REM.
4. The script finishes and its console window closes; pause can hold it for a lesson.
5. A doubled percent sign, for example %%A.

## Challenge: Build a status script

Create a script that prints a heading, shows the current directory, and waits for a key.

### Sample answer

~~~bat
@echo off
rem Show the script's working location.
echo Practice session
echo Current directory:
cd
pause
~~~

Save it as status.cmd with file extensions visible, then run it from your practice directory.

## References

- [Microsoft Learn: echo](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/echo)
- [Microsoft Learn: rem](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/rem)
- [Microsoft Learn: pause](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pause)
- [Microsoft Learn: Command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)