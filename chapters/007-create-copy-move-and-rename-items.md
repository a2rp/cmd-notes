# 007. Create, Copy, Move, and Rename Items

## Create a folder or empty file

Use md (or mkdir) to make a directory. Use type nul to create an empty file:

~~~bat
md "C:\cmd-practice\week1"
type nul > "C:\cmd-practice\week1\notes.txt"
~~~

These examples change the file system. Make sure the path points to a practice location you control. If a destination already exists, CMD may report an error; check with dir before repeating the command.

## Copy files

The basic form is copy source destination:

~~~bat
copy "C:\cmd-practice\notes.txt" "C:\cmd-practice\backup-notes.txt"
copy "C:\cmd-practice\*.txt" "C:\cmd-practice\week1"
~~~

The first copies one file to another name. The second copies matching text files into an existing folder. Inspect the source and destination before using wildcards. For many files or robust directory trees, xcopy or robocopy may be more appropriate; read their help first.

## Move and rename

~~~bat
move "C:\cmd-practice\draft.txt" "C:\cmd-practice\week1\draft.txt"
ren "C:\cmd-practice\week1\draft.txt" final.txt
~~~

move transfers an item to another location. ren (rename) changes its name in the same directory; give the new name, not a second path. Renaming can replace the apparent meaning of a file extension, so do not rename a file to a different type unless you know its real format.

## Work with spaces and confirm results

Quote the entire path whenever it may contain spaces. After a change, use dir to inspect both old and new locations. A successful message is not a substitute for checking the result. Avoid using wildcards until you have tested the same pattern with a read-only dir command.

## Exercises

1. Which command creates a directory?
2. What does copy do?
3. How is ren different from move?
4. Why run dir before copy *.txt?
5. Which command creates an empty file in this chapter?

### Answers

1. md or mkdir.
2. It makes a copy of a file or selected files at the destination.
3. ren changes a name in place; move changes the location and can also rename.
4. To see which files match and ensure the wildcard scope is correct.
5. type nul > filename.

## Challenge: Keep a backup before renaming

Create a folder named draft-work inside your practice folder, make a sample text file, copy it as a backup, then rename the original to final.txt.

### Sample answer

~~~bat
md "C:\cmd-practice\draft-work"
echo Example> "C:\cmd-practice\draft-work\draft.txt"
copy "C:\cmd-practice\draft-work\draft.txt" "C:\cmd-practice\draft-work\draft-backup.txt"
ren "C:\cmd-practice\draft-work\draft.txt" final.txt
dir "C:\cmd-practice\draft-work"
~~~

Use a scratch directory only. Confirm that both final.txt and draft-backup.txt appear.

## References

- [Microsoft Learn: md](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/md)
- [Microsoft Learn: copy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/copy)
- [Microsoft Learn: move](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/move)
- [Microsoft Learn: ren](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ren)