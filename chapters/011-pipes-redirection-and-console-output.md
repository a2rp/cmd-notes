# 011. Pipes, Redirection, and Console Output

## Standard input and output

A command usually reads input and writes normal output to the console. Error messages are often sent to a separate error stream. CMD operators can save or connect these streams.

## Redirect output to a file

~~~bat
dir /b > listing.txt
echo Second line>> listing.txt
type listing.txt
~~~

A single > creates or replaces the destination file. Double >> appends. Be careful: redirecting into an existing file can erase old contents before the command runs. Use a new filename for practice and inspect it after writing.

To discard ordinary output, redirect it to NUL:

~~~bat
some-command > NUL
~~~

This hides output, which can also hide information useful for diagnosing a failure. Avoid suppressing output while learning.

## Redirect input

The less-than sign provides a file as input to a command that supports standard input:

~~~bat
sort < names.txt
~~~

Not every command reads standard input in a useful way. Read that program's help before assuming redirection works.

## Connect commands with a pipe

The pipe symbol passes one command's output to another command's input:

~~~bat
dir /b | findstr /i ".txt"
~~~

Here dir produces names and findstr filters matching lines. A pipe is useful for text streams, but output may be transformed and errors may still appear separately. Run each command alone first so you understand its output.

## Redirect errors

The syntax 2> redirects error output:

~~~bat
some-command 2> errors.txt
~~~

An empty error file does not prove a task succeeded; inspect the command's exit code and normal output too. Combining streams is possible, but learn simple redirection first.

## Exercises

1. Which operator overwrites a text file?
2. Which operator appends?
3. What does | do?
4. What does > NUL do to ordinary output?
5. Does an empty error file guarantee success?

### Answers

1. >.
2. >>.
3. It sends one command's output into another command's input.
4. It discards that output from the visible console.
5. No. Check output and the exit code as well.

## Challenge: Save and filter a directory listing

Write a names-only directory listing to one file, then show only lines matching txt.

### Sample answer

~~~bat
dir /b > all-names.txt
findstr /i "txt" all-names.txt
~~~

Run this in a scratch directory. This filter is a text search, not a precise extension parser, so another name containing those letters may also match.

## Key ideas

- > overwrites, >> appends, < redirects input, and | connects commands.
- Redirection changes where output goes; it does not automatically mean a command succeeded.
- Keep output visible while learning and inspect results.

## References

- [Microsoft Learn: redirection operators](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-redirection-operators)
- [Microsoft Learn: findstr](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr)
- [Microsoft Learn: sort](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sort)