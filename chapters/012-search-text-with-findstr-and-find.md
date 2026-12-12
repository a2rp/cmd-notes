# 012. Search Text with FINDSTR and FIND

## Search one file

findstr searches text files for lines matching a string or pattern:

~~~bat
findstr "error" app.log
findstr /i "warning" app.log
findstr /n "TODO" *.txt
~~~

/i ignores letter case. /n prints line numbers. Multiple filenames can be supplied. Quote search text that contains spaces so it is treated as one argument.

FIND is an older, simpler search command:

~~~bat
find "error" app.log
find /i "warning" app.log
~~~

The commands differ in pattern support and options. Use findstr for its regular-expression and recursive options, but test patterns against sample text because Windows regular-expression syntax is limited and differs from other tools.

## Search folders recursively

~~~bat
findstr /s /i /n "TODO" *.txt
~~~

/s searches matching files in the current directory and subdirectories. Run it from a narrow project or practice folder. Recursive searches can be slow and include more files than expected.

The /c option treats a phrase as one literal search string:

~~~bat
findstr /i /c:"build failed" build.log
~~~

Without /c, spaces can separate multiple search terms depending on the form used. Consult findstr /? when exact matching matters.

## Regular-expression basics

findstr supports a limited regular-expression mode. For example, /r enables regular expressions explicitly; the default is also regular-expression interpretation in common forms, so learn the exact syntax from its help. /l requests literal text in supported versions and forms. Characters such as . and * may have special meanings. Do not copy a pattern from a different regex engine and assume it behaves the same.

## Read results and exit status

Matching lines are printed to standard output. If no match is found, there may be no lines; use the command's exit code for scripting decisions. Store a small known sample and compare behavior before building automation.

## Exercises

1. Which switch ignores case?
2. Which switch prints line numbers?
3. Which switch searches subdirectories?
4. Why limit the folder for recursive searches?
5. When should you use /c?

### Answers

1. /i.
2. /n.
3. /s.
4. A broad search may be slow and include unrelated or sensitive files.
5. To treat a multiword phrase as one literal search string.

## Challenge: Find TODO lines with line numbers

Search text files below the current practice folder without regard to case, and show line numbers.

### Sample answer

~~~bat
findstr /s /i /n "TODO" *.txt
~~~

Create a few harmless sample text files first. If there are no matching lines, the command may print nothing.

## References

- [Microsoft Learn: findstr](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr)
- [Microsoft Learn: find](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/find)
- [Microsoft Learn: command-line reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)