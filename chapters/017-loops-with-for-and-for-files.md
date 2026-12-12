# 017. Loops with FOR

## Repeat over a known list

FOR repeats a command for each item in a set. In an interactive CMD prompt, the loop variable uses one percent sign; in a batch file, it uses two:

~~~bat
for %N in (red green blue) do echo %N
~~~

In a .bat or .cmd file, write:

~~~bat
@echo off
for %%N in (red green blue) do echo %%N
~~~

This difference is a frequent source of errors when copying examples between a prompt and a script.

## Count with FOR /L

The /L form generates a sequence: start, step, end.

~~~bat
for /L %%N in (1,1,5) do echo Number %%N
for /L %%N in (10,-2,2) do echo %%N
~~~

The first example counts upward by one; the second counts downward by two. Choose a small range first. Large or infinite-looking loops can flood a console or perform unexpected work.

## Process files with FOR

~~~bat
for %%F in (*.txt) do echo Found %%F
for %%F in ("C:\cmd-practice\*.log") do echo Log: %%~nxF
~~~

The first operates on matching names in the current directory. FOR modifiers such as %%~nxF can extract a name and extension; use for /? to learn the modifier set. Test a loop with echo before replacing echo with a command that copies, moves, or deletes.

## Read lines with FOR /F

~~~bat
for /f "usebackq delims=" %%L in ("notes.txt") do echo Line: %%L
~~~

FOR /F tokenizes each line by default, often splitting at spaces and tabs. delims= keeps the entire line as one value. usebackq allows a quoted file path to be treated as a filename. Blank lines are skipped by default. FOR /F is not a fully general Unicode or CSV parser; complex data formats need a proper tool.

## Exercises

1. How many percent signs are used for a FOR variable in a batch file?
2. What does /L do?
3. Why test a file loop with echo first?
4. What does delims= change in a FOR /F options string?
5. Are blank lines normally processed by FOR /F?

### Answers

1. Two, for example %%F.
2. It generates a numeric sequence.
3. It confirms which files match before applying a modifying command.
4. It disables token separators so the whole line is captured.
5. No. Blank lines are skipped by default.

## Challenge: Print every text filename

Create a batch script that prints each .txt name in the current practice folder without modifying files.

### Sample answer

~~~bat
@echo off
for %%F in (*.txt) do echo Text file: %%F
pause
~~~

Run it in a directory with harmless sample text files. Confirm matching names with dir first.

## References

- [Microsoft Learn: for](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/for)
- [Microsoft Learn: command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)