# 028. Safe File Automation and Backups

## Plan before automating

Automation multiplies both correct work and mistakes. Before copying, moving, or removing files, define the source, destination, expected match set, overwrite behavior, and a recovery plan. Start with a small test tree containing disposable files.

## Use COPY or ROBOCOPY carefully

copy is suitable for simple file copies. robocopy is designed for robust directory copying and can copy subdirectories:

~~~bat
robocopy "C:\cmd-practice\source" "C:\cmd-practice\backup" *.txt /E
~~~

This example copies text files and subdirectories into a practice destination. Review robocopy /? for the exact switches and behavior for your Windows version. Avoid /MIR while learning: mirroring can delete destination files that are not present at the source.

Robocopy uses a range of exit codes. Codes below 8 generally indicate successful copying with varying conditions; 8 or higher indicates at least one failure. Check its documentation and inspect the destination rather than treating every nonzero code as failure.

## Keep a log and verify

~~~bat
robocopy "C:\cmd-practice\source" "C:\cmd-practice\backup" *.txt /E /LOG:"C:\cmd-practice\copy.log"
~~~

Use a log path you own. After a run, inspect the log, compare a few files, and confirm expected folders. A successful process status does not prove that you chose the correct source or destination.

## Safer script design

- Require explicit source and destination paths.
- Refuse to run if either path is empty or equal to a dangerous root.
- Echo the planned actions first.
- Use a dry-run or listing mode when supported.
- Keep backups separate from the source and verify them.
- Never use recursive deletion as routine cleanup without a reviewed plan.
- Avoid running as administrator unless required.
- Preserve logs but remove secrets and private data before sharing them.

## Exercises

1. Why is automation risk amplified?
2. Why avoid robocopy /MIR while learning?
3. Does every nonzero robocopy status mean failure?
4. What is one way to verify a backup?
5. Why should source and destination be explicit?

### Answers

1. One mistaken rule can affect many files or repeat unattended.
2. Mirroring can delete destination items absent from the source.
3. No. Robocopy uses several success statuses; consult its documentation, and treat 8 or higher as a failure indication.
4. Inspect the log and compare selected files or restore a test copy.
5. It reduces the chance that a relative path targets the wrong folder.

## Challenge: Design a backup rehearsal

Create a small source folder with two sample text files and a separate empty backup folder. Write the command you would use to copy those files, then list the backup and compare contents.

### Sample answer

~~~bat
robocopy "C:\cmd-practice\source" "C:\cmd-practice\backup" *.txt
dir "C:\cmd-practice\backup"
fc "C:\cmd-practice\source\one.txt" "C:\cmd-practice\backup\one.txt"
~~~

Use only disposable samples. Do not add mirroring or deletion switches to this rehearsal.

## References

- [Microsoft Learn: robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy)
- [Microsoft Learn: copy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/copy)
- [Microsoft Learn: xcopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/xcopy)