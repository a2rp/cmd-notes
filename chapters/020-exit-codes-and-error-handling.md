# 020. Exit Codes and Error Handling

## What is an exit code?

A command can report a numeric status when it finishes. Zero conventionally means success; nonzero commonly means an error or a special result. The meaning of each value depends on the command. Read its documentation rather than assuming every tool uses identical codes.

Inspect the status immediately after running the command:

~~~bat
dir "C:\cmd-practice"
echo Exit code: %ERRORLEVEL%
~~~

Running another command can replace the status, so do not wait too long before checking it. The dynamic ERRORLEVEL expansion can be shadowed by an ordinary environment variable named ERRORLEVEL; the batch form IF ERRORLEVEL is often more reliable.

## Chain based on success

~~~bat
mkdir "C:\cmd-practice\output" && echo Folder created
dir "C:\cmd-practice\missing" || echo Listing failed
~~~

&& runs the next command only if the previous command succeeded. || runs the next command when the previous command failed. These are convenient for short interactive sequences, but long scripts are easier to debug with explicit IF blocks.

## Use IF ERRORLEVEL

~~~bat
some-tool.exe
if errorlevel 1 (
  echo The tool reported a nonzero status.
  exit /b 1
)
echo The tool completed successfully.
~~~

IF ERRORLEVEL N checks whether the status is N or greater. Test higher thresholds first when distinguishing several ranges. Avoid running a placeholder such as some-tool.exe unless it is a real program you intend to test.

## Return a status from your own script

~~~bat
@echo off
if not exist "input.txt" (
  echo Required input is missing.
  exit /b 2
)
echo Input is ready.
exit /b 0
~~~

exit /b returns a status to the caller without closing the whole CMD host. Choose and document nonzero values if callers need to distinguish failure reasons. A script should not print “success” before it has checked the operations that matter.

## Capture output and errors

Use redirection to save standard output or error output separately:

~~~bat
some-tool.exe > output.txt 2> errors.txt
~~~

Review both files and the exit status. An empty error log does not prove success, and redirected output may be incomplete if a program uses other logging channels.

## Exercises

1. What status commonly means success?
2. What does && do?
3. What does || do?
4. Does if errorlevel 2 mean exactly 2?
5. How does exit /b differ from exit?

### Answers

1. Zero.
2. Runs the next command only after success.
3. Runs the next command if the prior command fails.
4. No. It checks whether the status is at least 2.
5. exit /b leaves the hosting CMD process open; exit can close the shell.

## Challenge: Stop when input is missing

Write a script that checks for input.txt, reports a clear error, and returns a nonzero status if absent.

### Sample answer

~~~bat
@echo off
if not exist "input.txt" (
  echo Error: input.txt was not found.
  exit /b 1
)
echo Input file is ready.
exit /b 0
~~~

Run it in a disposable practice folder with and without the sample file. Check the returned status from a caller or a carefully sequenced interactive command.

## References

- [Microsoft Learn: exit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/exit)
- [Microsoft Learn: if](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/if)
- [Microsoft Learn: command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)