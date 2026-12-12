# 008. Delete Files and Folders Safely

## Deletion is permanent enough to require care

del removes files; rd (also called rmdir) removes directories. They do not provide a simple undo. Practice only with disposable files in a scratch folder. Never test deletion syntax on a project, personal folder, Windows directory, or drive root.

Start with inspection:

~~~bat
cd /d "C:\cmd-practice"
dir
dir "C:\cmd-practice\old-notes.txt"
~~~

Confirm the exact working directory and target name. For an important file, make a backup first. If a command target expands through a wildcard, inspect the matching set with dir before deleting anything.

## Delete a file

~~~bat
del "C:\cmd-practice\old-notes.txt"
~~~

The prompt may or may not ask for confirmation depending on options and environment. A missing file produces an error. Do not add /q or /s just to suppress messages; quiet or recursive modes make mistakes harder to notice.

A wildcard such as *.tmp can match many files:

~~~bat
dir "C:\cmd-practice\*.tmp"
~~~

Use this read-only preview first. Only if the preview is exactly the intended disposable set should you consider deletion. Quoting a wildcard path does not make deletion reversible.

## Remove folders

An empty folder can be removed with:

~~~bat
rd "C:\cmd-practice\empty-folder"
~~~

To remove a folder tree and its contents, rd /s is destructive. It can permanently remove many files. Do not use /q in practice examples. If you need cleanup, inspect the entire target path, list its contents, and prefer deleting a known disposable test folder through File Explorer when that is easier to verify.

## Safer habits

- Use a dedicated, clearly named test directory.
- Run cd and dir immediately before deletion.
- Avoid broad wildcards, drive roots, environment-variable expansions, and copied commands you do not understand.
- Do not assume Ctrl+C will restore a deleted file.
- For valuable data, maintain a separate backup and verify it can be opened.
- If a command reports access denied, do not escalate privileges until you understand why.

## Exercises

1. Which command deletes a file?
2. Which command removes an empty directory?
3. Why is dir *.tmp safer to run before del *.tmp?
4. What extra risk comes with rd /s?
5. Is /q a good beginner shortcut?

### Answers

1. del.
2. rd or rmdir.
3. It previews the matching files without changing them.
4. It can remove a directory tree and its contents.
5. No. Quiet modes hide feedback; beginners should keep output visible.

## Challenge: Clean only a disposable test file

Create a scratch file called temporary.tmp, confirm it exists, remove only that file, and confirm it is gone.

### Sample answer

~~~bat
cd /d "C:\cmd-practice"
echo disposable> temporary.tmp
dir temporary.tmp
del temporary.tmp
dir temporary.tmp
~~~

The final dir should report that the target cannot be found. Do not substitute a real folder or personal file.

## References

- [Microsoft Learn: del](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/del)
- [Microsoft Learn: rd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/rd)