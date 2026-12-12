# 016. Conditions with IF and ERRORLEVEL

## Make a decision

The IF command conditionally runs commands. Common forms test whether a file or folder exists, compare text, or check an exit status.

~~~bat
if exist "settings.ini" echo Settings file found
if not exist "settings.ini" echo Settings file is missing
~~~

The path is interpreted from the current directory unless it is absolute. In scripts, verify or set the working directory before relying on a relative name.

## Compare text and numbers

~~~bat
if "%CHOICE%"=="yes" echo Continuing
if "%CHOICE%"=="no" echo Stopping
if 5 GTR 3 echo Five is greater
~~~

Text comparisons use equality. Quote expanded text so empty values and spaces do not break the comparison. Numeric comparison operators include EQU, NEQ, LSS, LEQ, GTR, and GEQ. They are for numbers, not arbitrary strings.

CMD comparisons are usually case-insensitive unless a case-sensitive option is requested. If a value can contain quotes or shell metacharacters, simple expansion may be unsafe. Validate input and avoid building executable command text from untrusted data.

## Understand ERRORLEVEL

Commands commonly set an exit status: zero usually means success, nonzero usually indicates a problem. In a batch script, the traditional form is:

~~~bat
if errorlevel 1 echo The previous command reported status 1 or higher
~~~

Important: if errorlevel N means the current status is N or greater, not exactly N. When checking several thresholds, test higher values first. For an exact comparison, use an appropriate numeric comparison after capturing the value carefully.

The variable %ERRORLEVEL% often exposes the current status, but an ordinary environment variable with the same name can shadow dynamic expansion. The IF ERRORLEVEL form avoids that particular confusion.

## Parentheses and command groups

~~~bat
if exist "report.txt" (
  echo Report is ready.
  type "report.txt"
) else (
  echo Report is not available.
)
~~~

Keep the parentheses paired. Percent variables inside blocks may expand before the block runs; use delayed expansion only when necessary and be mindful of exclamation marks in data.

## Exercises

1. What does if exist test?
2. Does if errorlevel 2 mean exactly 2?
3. Which comparison operator means greater than or equal?
4. Why quote a possibly empty text variable?
5. What status commonly represents success?

### Answers

1. Whether the specified file or directory exists.
2. No. It tests for 2 or greater.
3. GEQ.
4. Quotes keep the comparison syntactically valid when the value is empty or contains spaces.
5. Zero.

## Challenge: Test for an input file

Write a script that reports whether sample.txt exists in the current directory.

### Sample answer

~~~bat
@echo off
if exist "sample.txt" (
  echo Found sample.txt
) else (
  echo sample.txt is missing
)
~~~

Create or remove a disposable sample file in your practice directory to test both branches.

## References

- [Microsoft Learn: if](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/if)
- [Microsoft Learn: command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)