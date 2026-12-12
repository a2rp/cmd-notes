# 025. Windows Maintenance Tools from CMD

## Inspection is different from repair

Windows includes command-line tools for checking system files, servicing the component store, and examining disks. Some can make broad changes, require an elevated terminal, or take a long time. This chapter explains what they are for; do not run repair operations just to practise.

## System File Checker

SFC checks protected Windows system files. Its help can be inspected with:

~~~bat
sfc /?
~~~

The commonly documented /scannow operation verifies protected files and attempts repairs. It can require administrator rights and may take time. Before using it on a real machine, read current Microsoft guidance, save work, and make sure backups are available.

## DISM servicing

DISM can inspect or service Windows images. Inspect its command help first:

~~~bat
dism /?
dism /Online /?
~~~

Options and behavior depend on the selected image and Windows version. A repair command can contact Windows Update or a configured repair source and can change system state. Do not copy a long DISM command from a forum without confirming the target, source, and official documentation.

## Check Disk

chkdsk checks a volume's file system. A scan may require elevated rights, and some repairs may need the volume locked or Windows restarted. Review syntax first:

~~~bat
chkdsk /?
~~~

Before disk repair, back up important files. A drive reporting errors may be failing; repeated writes can increase risk. Seek appropriate support for valuable or business-critical data.

## Use a safe decision process

1. Record the exact symptom and any error code.
2. Identify the correct Windows version and target volume.
3. Read the current official documentation.
4. Save work and verify backups.
5. Use the least invasive diagnostic step.
6. Ask an administrator or support professional when the system is managed or the data is important.

Do not disable protections or use repair commands to bypass organizational policy.

## Exercises

1. What does SFC inspect?
2. Why is DISM not a harmless practice command?
3. What should you do before disk repair?
4. How can you inspect command syntax without starting a repair?
5. What is a suitable first step when an unfamiliar error appears?

### Answers

1. Protected Windows system files.
2. It can service an image, change system state, require elevation, or use external repair sources.
3. Back up important data and review official guidance.
4. Use its help form, such as chkdsk /? or sfc /?.
5. Record the error and research the specific message before changing the system.

## Challenge: Build a maintenance decision note

Write a short note with the symptom, exact error text, affected drive or component, backup status, and the Microsoft documentation you would consult before any repair.

### Sample answer

~~~text
Symptom: Windows reported file-system errors on a data volume.
Exact message: [copy the message]
Affected volume: [confirm the drive]
Backup checked: Yes / No
Next step: Read Microsoft chkdsk guidance; do not start repair until the data is backed up.
~~~

This planning task is safe; it does not modify the system.

## References

- [Microsoft Learn: System File Checker](https://support.microsoft.com/en-us/windows/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system-files-79aa86cb-ca52-166a-92a3-966e85d4094e)
- [Microsoft Learn: DISM](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/what-is-dism)
- [Microsoft Learn: chkdsk](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chkdsk)