# 029. Batch Scripting Projects and Exercises

This chapter combines skills from earlier lessons. Build each project in a scratch folder and read the code before running it. The sample solutions are intentionally simple and do not process valuable files.

## Project 1: Environment report

Goal: save the current date, computer name, and working directory to a report.

### Plan

Choose an explicit output folder, print readable headings, write output to a new report name, and inspect the result. The report includes identifying information, so do not publish it without review.

### Sample solution

~~~bat
@echo off
setlocal
cd /d "C:\cmd-practice"
(
  echo CMD Practice Report
  echo Computer:
  hostname
  echo Current directory:
  cd
  echo Date:
  date /t
) > environment-report.txt
type environment-report.txt
endlocal
~~~

## Project 2: Search a sample log

Goal: find lines containing ERROR in a small text log and save the matches.

### Sample solution

~~~bat
@echo off
setlocal
cd /d "C:\cmd-practice"
if not exist "sample.log" (
  echo Missing sample.log
  exit /b 1
)
findstr /i /n "ERROR" sample.log > error-lines.txt
if errorlevel 1 (
  echo No matching lines were found, or the search reported a problem.
  exit /b 1
)
echo Search output:
type error-lines.txt
exit /b 0
~~~

This example handles “no match” and an error with one simple status path; findstr status details can vary by result. Create a harmless log with a few known lines and test both a matching and nonmatching search.

## Project 3: Rehearsed backup

Goal: copy only text files from a disposable source folder to a separate backup folder, then inspect the destination.

### Sample solution

~~~bat
@echo off
setlocal
set "SOURCE=C:\cmd-practice\source"
set "DEST=C:\cmd-practice\backup"
if not exist "%SOURCE%" (
  echo Source folder not found.
  exit /b 2
)
if not exist "%DEST%" md "%DEST%"
echo Planned source: %SOURCE%
echo Planned destination: %DEST%
robocopy "%SOURCE%" "%DEST%" *.txt /E
if errorlevel 8 (
  echo Robocopy reported a failure. Review its output.
  exit /b 1
)
echo Review copied files before relying on this backup.
dir "%DEST%"
exit /b 0
~~~

Robocopy status values below 8 are generally nonfailure results, but inspect documentation and output. This sample avoids mirroring and deletion options. A real backup needs independent storage, verification, and a restore test.

## Practice questions

1. Why does Project 1 warn about sharing its report?
2. What makes the backup safer than a mirror operation?
3. What should you do before trusting a backup?
4. How can you test the search project when there is no match?
5. Why use explicit source and destination variables?

### Answers

1. It contains computer identity and location details.
2. It copies selected files and avoids deleting destination-only items.
3. Inspect it and test restoring a sample.
4. Create a sample log without ERROR and observe the status/output path.
5. It makes the intended paths visible and easier to review.

## Final mini-challenge: Add a summary

Extend the environment report to include the Windows version and a count of text files in the practice directory.

### Sample answer

~~~bat
@echo off
setlocal
cd /d "C:\cmd-practice"
(
  echo Windows:
  ver
  echo Text files:
  dir /b *.txt
) > summary.txt
type summary.txt
endlocal
~~~

This lists filenames rather than calculating a numeric count. For beginner CMD, a transparent listing is preferable to a fragile counter. Use a new output filename so the report does not overwrite an important file.

## References

- [Microsoft Learn: findstr](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/findstr)
- [Microsoft Learn: robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy)
- [Microsoft Learn: setlocal](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setlocal)
- [Microsoft Learn: for](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/for)