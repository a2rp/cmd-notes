# 019. Batch Arguments and SHIFT

## Positional arguments

When a batch file runs, %0 is the script name, %1 is the first argument, %2 the second, and so on up to %9. Use %~1 to remove surrounding quotes from the first argument, or a modifier such as %~f1 for a fully qualified path where applicable.

Save this as show-args.cmd:

~~~bat
@echo off
echo Script: %0
echo First argument: %1
echo First argument without outer quotes: %~1
echo All arguments: %*
~~~

Run it with a quoted path or phrase:

~~~bat
show-args.cmd "C:\cmd practice\notes.txt" "second value"
~~~

Quoting protects spaces during invocation. Keep arguments quoted when forwarding them to another command. Do not treat an argument as trusted executable text.

## SHIFT through many arguments

The numbered parameters stop at %9. SHIFT moves each argument down one position: old %2 becomes %1, old %3 becomes %2, and so on. This lets a script process an arbitrary number of arguments.

~~~bat
@echo off
:next
if "%~1"=="" goto :done
echo Argument: %~1
shift
goto :next
:done
echo All arguments processed.
~~~

This simple pattern treats an empty argument like end-of-input, so it cannot distinguish a deliberately empty parameter from no more parameters. More robust parsers track a count or accept a clearly defined argument format.

## Forward arguments

Use %* when forwarding the original argument list. Inside a called subroutine, positional variables may represent subroutine arguments. Carefully quote individual values rather than concatenating untrusted text into a command. Test with spaces and special characters in a harmless echo-only script.

## Exercises

1. What does %1 refer to?
2. What does %* represent?
3. What changes after SHIFT?
4. Why quote an argument containing spaces?
5. Does %~1 make arbitrary input safe to execute?

### Answers

1. The first argument supplied to the batch file or called routine.
2. The full argument list.
3. Each positional argument moves down by one number.
4. Quotes keep the value together as one argument.
5. No. It only removes surrounding quotes; validation is still required.

## Challenge: Print arguments one by one

Write an echo-only batch file that prints each non-empty argument until none remain.

### Sample answer

~~~bat
@echo off
:next
if "%~1"=="" goto :done
echo Received: %~1
shift
goto :next
:done
exit /b
~~~

Test with names containing spaces. This example intentionally treats an empty string as the end of the list.

## References

- [Microsoft Learn: shift](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/shift)
- [Microsoft Learn: call](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/call)
- [Microsoft Learn: command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)