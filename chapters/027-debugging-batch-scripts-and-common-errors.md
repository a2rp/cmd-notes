# 027. Debugging Batch Scripts and Common Errors

## Start with a reproducible symptom

When a script fails, record the exact command, current directory, input files, output, and error message. Reproduce with a small sample. Change one thing at a time so you can identify which change affected the result.

## Make output visible

Temporarily remove or comment out @echo off to see each command as it runs. Add clear checkpoints:

~~~bat
echo Step 1: checking input
if not exist "input.txt" (
  echo Missing input.txt
  exit /b 1
)
echo Step 2: processing
~~~

Use echo statements to print paths and values. Do not print secrets or tokens to logs.

## Check common causes

- Wrong working directory: print cd and use explicit paths.
- Misspelled filename: inspect with dir.
- Path with spaces: quote the whole path.
- Missing file: use if exist before processing.
- Wrong loop-variable syntax: batch files use %%A; interactive CMD uses %A.
- Parenthesis block parsing: percent variables may expand earlier than expected.
- Delayed expansion: exclamation marks in data may be changed.
- Hidden extension: verify a script did not save as .cmd.txt.
- Encoding issue: inspect code page and preserve the original file.
- Redirection: > may overwrite output unexpectedly.

## Check exit codes immediately

~~~bat
some-command
echo Exit code: %ERRORLEVEL%
~~~

Another command can change the current status, so inspect promptly. Prefer explicit error paths and exit /b codes in scripts. If a command has a documented special status, follow its documentation.

## Reduce a failing example

Copy only the few lines needed to reproduce the failure into a new scratch script. Replace destructive commands with echo. For a file loop, first show intended targets:

~~~bat
for %%F in (*.txt) do echo Would process: %%F
~~~

Only after confirming the list should you add a real operation. Keep an untouched copy of the original script while experimenting.

## Exercises

1. What should you record when a script fails?
2. How can you inspect which files a loop would process without changing them?
3. Why may %ERRORLEVEL% be wrong after extra commands ran?
4. Name two causes of a path error.
5. Why replace a destructive operation with echo during debugging?

### Answers

1. Command, current folder, inputs, output, and exact error.
2. Use a FOR loop that echoes each matched filename.
3. Later commands can replace the status.
4. Wrong working directory, misspelling, missing folder, or unquoted spaces.
5. It lets you verify intended targets without altering data.

## Challenge: Add a diagnostic mode

Create a small script that prints its current directory and checks for input.txt, returning a nonzero status if missing.

### Sample answer

~~~bat
@echo off
echo Working directory:
cd
if not exist "input.txt" (
  echo Diagnostic: input.txt is missing.
  exit /b 1
)
echo Diagnostic: input.txt exists.
exit /b 0
~~~

Test in a scratch folder with and without the file. Avoid using this pattern to process valuable files until the full workflow is tested.

## References

- [Microsoft Learn: command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)
- [Microsoft Learn: if](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/if)
- [Microsoft Learn: for](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/for)