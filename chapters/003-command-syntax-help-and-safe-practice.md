# 003. Command Syntax, Help, and Safe Practice

## A simple command pattern

Many CMD commands have a name, options, and arguments:

~~~text
command  option  argument
~~~

For example, dir /b "C:\Program Files" uses the command name dir, /b for a bare listing, and a folder path. Not every command uses all three parts. Spaces separate arguments, while quotation marks keep a path containing spaces together.

## Ask for help before guessing

~~~bat
dir /?
copy /?
help
help cd
~~~

/? commonly displays help for an individual command. help lists commands, and help command requests details where supported. Some third-party programs use their own switches such as --help; check that program’s documentation because formats differ.

Read syntax carefully. Square brackets in documentation often mean “optional”; they are explanatory notation and are not usually typed literally. A vertical bar can mean “choose one” in documentation, but in a real CMD command | pipes output. Separate documentation notation from shell syntax.

## Options, arguments, and quoting

~~~bat
dir /a /b "C:\Program Files"
type "C:\cmd-practice\notes file.txt"
~~~

If the file does not exist, type reports an error. That feedback is useful: check the path with cd and dir. For commands that accept source and destination, verify which position means which before execution.

## Chaining and redirection

CMD gives special meaning to &, &&, ||, |, <, and >. For example, && runs a second command only if the first succeeds. A single & separates commands. > writes output to a file and replaces an existing file; >> appends. These operators are powerful because one pasted line can perform multiple actions.

Before running a command copied from a web page, inspect every part: executable name, switches, paths, quotes, separators, and redirections. Avoid running unexplained commands as administrator. If a command changes files, practise first with disposable files in a scratch folder.

## A deliberate help workflow

1. Identify the command name.
2. Request help with command /?.
3. Find the exact option and argument order.
4. Test a read-only form first, such as listing a folder.
5. Confirm paths before writing, moving, or removing data.
6. Read results and errors; do not ignore them.

## Exercises

1. How do you request built-in help for copy?
2. In dir /b "C:\My Files", which part is the path argument?
3. What does > generally do in CMD?
4. Are brackets in documentation always typed literally?
5. What should you inspect before running a pasted command?

### Answers

1. Run copy /?.
2. The quoted path C:\My Files is one argument.
3. It redirects output to a file and can overwrite an existing file.
4. No. They often mark optional syntax; consult the command’s help.
5. The executable, switches, paths, quoting, chaining operators, redirection, and privilege level.

## Challenge: Safely inspect a command

You need to list files in a practice folder. Write the help command and a read-only listing command.

### Sample answer

~~~bat
dir /?
dir "C:\cmd-practice"
~~~

The first requests syntax help. The second lists the chosen folder without changing it. Replace the example path with your scratch folder.

## Key ideas

- Help is part of the workflow, not a last resort.
- Quoting keeps a spaced path together.
- Redirection and chaining can make a pasted line perform several actions.
- Understand a command and its paths before running it.

## References

- [Microsoft Learn: Windows commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn: Command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)
- [Microsoft Learn: copy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/copy)