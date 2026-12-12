# 015. Batch Variables, Input, and Arithmetic

## Set and read a variable

set stores a value in the current CMD process:

~~~bat
@echo off
set "COURSE=Command Prompt"
echo Studying %COURSE%
~~~

The quoted assignment form protects against accidental trailing spaces. Quotes are not part of the stored value. Variable names are conventionally uppercase for readability, but CMD variable names are not case-sensitive.

Use set without an argument to list variables. That listing can contain private machine details, so do not publish it without review.

## Ask for input

set /p reads a line typed by the user:

~~~bat
@echo off
set /p "NAME=What is your name? "
echo Hello, %NAME%.
~~~

Input is plain text, not trusted data. Avoid inserting user input into commands that delete, move, or execute files. Validate it before using it as a path or option.

## Arithmetic with SET /A

~~~bat
set /a "TOTAL=7+5"
echo %TOTAL%
set /a "TOTAL+=3"
echo %TOTAL%
~~~

set /a evaluates integer arithmetic. Division truncates toward zero, so 7/2 produces 3 rather than 3.5. Operators include addition, subtraction, multiplication, division, and remainder. Variable names inside a set /a expression do not need percent expansion.

Do not confuse arithmetic values with arbitrary text. A variable holding text such as “seven” cannot be treated as a number.

## Expansion timing and parentheses

In a batch file, percent variables are usually expanded when a command line or parenthesized block is parsed. This can surprise beginners:

~~~bat
@echo off
set "COUNT=0"
for %%N in (one two) do (
  set /a COUNT+=1
  echo Percent expansion may show the earlier parsed value: %COUNT%
)
~~~

For values that must update inside a block, delayed expansion can help:

~~~bat
@echo off
setlocal EnableDelayedExpansion
set "COUNT=0"
for %%N in (one two) do (
  set /a COUNT+=1
  echo Current count: !COUNT!
)
endlocal
~~~

Delayed expansion can alter exclamation marks in data. Enable it only where needed, especially when processing arbitrary text or file names.

## Exercises

1. What does set /p do?
2. How do you safely assign text containing spaces?
3. What is the result of integer expression 7/2 in set /a?
4. Why may %COUNT% appear unchanged inside a loop block?
5. What punctuation reads a delayed-expansion variable?

### Answers

1. It displays a prompt and reads user input into a variable.
2. Use set "NAME=some text".
3. 3, because the result is an integer.
4. Percent expansion occurs when the block is parsed, before its commands run.
5. Exclamation marks, as in !COUNT!, while delayed expansion is enabled.

## Challenge: Ask for a number and add one

Write a script that reads an integer, adds one, and prints the result.

### Sample answer

~~~bat
@echo off
set /p "VALUE=Enter a whole number: "
set /a "NEXT=VALUE+1"
echo The next number is %NEXT%.
pause
~~~

Try valid whole-number input first. This simple example does not validate arbitrary text; malformed input can produce an error or unintended arithmetic.

## References

- [Microsoft Learn: set](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/set_1)
- [Microsoft Learn: setlocal](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setlocal)
- [Microsoft Learn: endlocal](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/endlocal)