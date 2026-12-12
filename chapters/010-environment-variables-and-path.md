# 010. Environment Variables and PATH

## What is an environment variable?

An environment variable is a named value available to programs in a process. CMD commonly expands a variable written between percent signs. For example, %CD% is the current directory and %USERNAME% is the current user name:

~~~bat
echo %CD%
echo %USERNAME%
set
~~~

set without a name lists environment variables. Treat output as potentially private: it may include account, tool, or machine details. Do not paste it publicly without reviewing it.

## Set a variable for the current session

~~~bat
set "COURSE=CMD practice"
echo %COURSE%
set COURSE
~~~

The quoted assignment form prevents accidental spaces from becoming part of the value. The quotation marks are not included in the value. This variable exists only in the current CMD process and children it starts; closing the shell removes it.

To clear a variable, use set COURSE= with nothing after the equals sign. Confirm the name carefully so you do not clear the wrong value.

## PATH and command lookup

PATH is a semicolon-separated list of directories where Windows looks for executable programs when you type a command without a full path. Display it with:

~~~bat
echo %PATH%
~~~

Avoid replacing PATH casually. A mistake can make ordinary commands hard to locate. For one temporary session, append a known tool folder like this:

~~~bat
set "PATH=%PATH%;C:\Tools\Example"
~~~

Only use a real, trusted directory. Prefer the tool's official installer or documented setup process for permanent changes. setx can write persistent environment variables, but careless use can truncate or damage values and usually does not update the current shell. Back up and understand the existing setting before changing it.

## Expansion inside batch files

In a batch script, percent expansion often happens when a line or block is parsed. Delayed expansion uses exclamation marks and is enabled with setlocal enabledelayedexpansion. This is useful in some loops, but exclamation marks in data can be altered. Learn the exact context before relying on it; chapter 015 gives examples.

## Exercises

1. How do you display USERNAME?
2. Does a variable created with set survive after closing CMD?
3. What separates directories inside PATH on Windows?
4. Why is replacing PATH risky?
5. Does setx immediately change PATH in the current window?

### Answers

1. Run echo %USERNAME%.
2. No. A normal set assignment is session-local.
3. Semicolons.
4. Programs may no longer be found if required directories are lost.
5. Usually no; a new process is needed to receive persistent changes.

## Challenge: Create and remove a temporary variable

Create a variable named COURSE with value CMD practice, display it, then clear it.

### Sample answer

~~~bat
set "COURSE=CMD practice"
echo %COURSE%
set COURSE=
echo [%COURSE%]
~~~

The last output should show empty brackets. The assignment applies only to this CMD session.

## Key ideas

- Environment variables pass settings to programs.
- set assignments are normally temporary to the current CMD process tree.
- PATH controls executable lookup; inspect before changing.
- Do not expose environment dumps because they may contain private values.

## References

- [Microsoft Learn: set](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/set_1)
- [Microsoft Learn: path](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/path)
- [Microsoft Learn: setx](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setx)