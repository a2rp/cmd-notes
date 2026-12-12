# 018. Labels, GOTO, and CALL Subroutines

## Labels and GOTO

A label starts with a colon and names a place in a batch file. GOTO transfers execution to that label:

~~~bat
@echo off
echo Starting
goto :done
echo This line is skipped
:done
echo Finished
~~~

Labels are useful for simple branching and error paths. Excessive GOTO statements make a script hard to follow; prefer IF blocks and small subroutines for ordinary structure. Avoid jumping into the middle of a parenthesized block.

## CALL a subroutine

A label can be invoked as a subroutine using call:

~~~bat
@echo off
call :ShowMessage
echo Returned to the main script
exit /b

:ShowMessage
echo This is a helper routine
exit /b
~~~

CALL runs the labeled section and returns when it reaches exit /b or another appropriate return point. The exit /b command exits the current batch script or returns from a called subroutine without closing the entire CMD window.

## Return a status

A subroutine can return a status code:

~~~bat
@echo off
call :CheckFile "sample.txt"
if errorlevel 1 echo File check failed
exit /b

:CheckFile
if exist "%~1" exit /b 0
exit /b 1
~~~

%~1 is the first argument with surrounding quotes removed. The example checks a simple filename; validate paths when inputs come from untrusted sources. The caller checks whether the returned status is at least 1.

## Use labels clearly

Use descriptive labels such as :ShowHelp or :MissingFile. Put the main flow near the top, then helper routines below it. Add comments where control flow is not obvious. Make sure every branch has a clear end or return; otherwise execution may fall through into a routine unintentionally.

## Exercises

1. What does GOTO do?
2. What does CALL do when used with a label?
3. How does exit /b differ from closing the CMD window?
4. How can a routine return failure?
5. Why use descriptive label names?

### Answers

1. It jumps to a matching label in the batch script.
2. It invokes a subroutine and returns to the caller when the routine exits.
3. It exits the batch context or returns from the routine while leaving the hosting CMD process available.
4. Use exit /b with a nonzero status.
5. They make branches and script flow easier to understand.

## Challenge: Reuse a greeting routine

Make a script that calls a greeting routine twice, then returns from the script.

### Sample answer

~~~bat
@echo off
call :Greet
call :Greet
exit /b

:Greet
echo Hello from a reusable routine.
exit /b
~~~

Observe that execution returns to the next line after each call.

## References

- [Microsoft Learn: call](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/call)
- [Microsoft Learn: goto](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/goto)
- [Microsoft Learn: exit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/exit)