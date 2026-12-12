# 030. CMD Cheat Sheet and Capstone

Use this chapter to review common commands. Run help with command /? before using an unfamiliar switch.

## Everyday reference

| Need | Command or pattern | Notes |
|---|---|---|
| Show current folder | cd | No argument prints location |
| Change drive and folder | cd /d D:\Folder | Quote a path with spaces |
| List files | dir /a /o:n | Includes attributes; sorts by name |
| Create folder | md "Practice\New" | Creates a directory |
| Copy file | copy source destination | Confirm source and target |
| Move file | move source destination | Changes location |
| Rename file | ren old.txt new.txt | Rename within the directory |
| Read text | type file.txt | Use more for paging |
| Search text | findstr /i /n "word" *.txt | Ignore case and show line number |
| Compare text | fc first.txt second.txt | Review reported differences |
| Set variable | set "NAME=value" | Current session |
| Test a path | if exist "file.txt" ... | Use inside batch files |
| Loop over names | for %%F in (*.txt) do ... | Two percent signs in a batch file |
| Inspect network | ipconfig | /all reveals more details |
| Inspect processes | tasklist | Do not terminate blindly |

## Remember key syntax

- Absolute paths start at a drive or network root; relative paths depend on the current directory.
- Quote paths that contain spaces.
- In an interactive FOR command use %F; in a batch file use %%F.
- > overwrites, >> appends, and | pipes text between commands.
- Zero commonly indicates success; read each program's documentation for its actual exit codes.
- CMD and PowerShell have different syntax.

## Challenge: Build a read-only folder report

Create a report for a practice directory with its location, visible text filenames, and lines containing a chosen word from a sample log. The script reads source files and writes one report. It does not move or delete anything.

### Prepare sample data

In a scratch folder, create sample.log with a few lines, including one line with ERROR. Keep all files disposable. Save the script below as folder-report.cmd and replace C:\cmd-practice with your own scratch path.

### Sample solution

~~~bat
@echo off
setlocal
if not exist "C:\cmd-practice" (
  echo Practice folder not found.
  exit /b 2
)
cd /d "C:\cmd-practice"
if not exist "sample.log" (
  echo sample.log is missing.
  exit /b 3
)
(
  echo CMD Folder Report
  echo Location:
  cd
  echo Text files:
  dir /b *.txt
  echo Matching log lines:
) > folder-report.txt
findstr /i /n "ERROR" sample.log >> folder-report.txt
if errorlevel 2 goto :search_error
if errorlevel 1 echo No matching lines found.>> folder-report.txt
echo Report written. Review it before sharing:
type folder-report.txt
exit /b 0

:search_error
echo The search command failed. Review the path and permissions.
exit /b 4
~~~

The search status is checked immediately: status 0 means matches were found, 1 means no match, and 2 or higher indicates an error. Verify this behavior against the findstr documentation and your Windows version. The report may contain machine-specific paths and filenames; review it before sharing. The script writes to a new report name in the practice folder and replaces an older report with that same name.

## Capstone review questions

1. Why use a practice folder?
2. What happens if folder-report.txt already exists when > runs?
3. Which loop form belongs in a batch file?
4. Why review the report before sharing?
5. What would you improve before using this script on valuable data?

### Answers

1. It isolates changes from personal and system files.
2. It is overwritten.
3. Use %%F in a batch file.
4. It may contain paths, filenames, or other identifying details.
5. Validate paths, handle “no match” separately, preserve logs, and test with disposable data.

## Continue learning

Windows commands and behavior can differ by edition and release. Consult Microsoft documentation for the exact command and options you intend to use. Prefer PowerShell or another modern tool when CMD's quoting, Unicode, or data-processing limits make a task difficult. Continue testing with small, disposable inputs.

## References

- [Microsoft Learn: Windows commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn: Command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)
- [Microsoft Learn: command redirection operators](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-redirection-operators)
- [Microsoft Learn: for](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/for)
- [Microsoft Learn: findstr](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr)