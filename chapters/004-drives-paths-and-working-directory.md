# 004. Drives, Paths, and the Working Directory

## The working directory

CMD keeps a current working directory. A relative path such as notes.txt refers to a file under that directory. An absolute path names its location from a drive root, such as C:\Users\Asha\cmd-practice\notes.txt.

Check the current directory:

~~~bat
cd
echo %CD%
~~~

The prompt normally displays the active drive and directory. A path beginning with a drive letter does not always switch the active drive in classic CMD. Typing D: switches to the stored current directory for drive D. Use cd /d when you want to change both drive and directory.

## Absolute and relative paths

Suppose the current directory is C:\Work\Demo:

- notes.txt means C:\Work\Demo\notes.txt.
- data\input.txt means C:\Work\Demo\data\input.txt.
- ..\Readme.txt means C:\Work\Readme.txt.
- C:\Temp\input.txt is an absolute path.

A single dot represents the current directory; two dots represent its parent. A relative path starts from the process’s current directory, not necessarily from the directory containing a batch file.

## Drives and changing location

~~~bat
C:
D:
cd /d D:\Projects\Demo
~~~

The first two commands switch drive context. The final command changes drive and directory together. If D: is unavailable, CMD reports that it cannot find the drive. Removable drives and mapped network drives may appear or disappear between sessions.

## Spaces, network paths, and long names

Quote paths containing spaces:

~~~bat
dir "C:\Program Files"
type "C:\cmd practice\lesson.txt"
~~~

A network share uses a UNC path such as \\server\share\folder. CMD generally cannot make a UNC path its current directory with ordinary cd; pushd can map it to a temporary drive letter in many environments. Network access also depends on connectivity and permissions.

Windows supports long paths in some configurations, but individual commands and older programs may still impose limits. If a path fails, check spelling, quotes, drive availability, parent directories, and permissions.

## Verify before changing files

~~~bat
cd /d "C:\cmd-practice"
cd
dir
~~~

Confirm that the prompt is your scratch folder before running a command that writes or removes files. This small check prevents many mistakes caused by an unexpected working directory.

## Exercises

1. Current directory is C:\Work\Demo. What does ..\notes.txt refer to?
2. Which command changes to D:\Lessons even if you are on C:?
3. Why quote C:\Program Files?
4. What does %CD% display?
5. Does notes.txt always refer to the same file?

### Answers

1. C:\Work\notes.txt.
2. cd /d D:\Lessons.
3. Otherwise the space may separate the path into multiple arguments.
4. The current working directory in CMD.
5. No. A relative path depends on the current directory.

## Challenge: Navigate to a practice folder on another drive

From any drive, switch to E:\CMD Practice and verify the result.

### Sample answer

~~~bat
cd /d "E:\CMD Practice"
cd
dir
~~~

Replace the drive and folder with a location that exists. If E: is unavailable, use a real practice path on your computer.

## Key ideas

- Absolute paths name a location from a root; relative paths depend on current location.
- cd /d changes both drive and folder.
- Quote paths with spaces and verify the working directory before file operations.
- Network access and permissions can affect whether a path works.

## References

- [Microsoft Learn: cd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd)
- [Microsoft Learn: path](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/path)
- [Microsoft Learn: pushd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pushd)