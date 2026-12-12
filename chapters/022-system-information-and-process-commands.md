# 022. System Information and Process Commands

## Read basic machine information

These built-in tools display information; exact output depends on Windows edition and permissions:

~~~bat
ver
hostname
whoami
systeminfo
~~~

ver prints a Windows version string. hostname prints the computer name. whoami identifies the current account. systeminfo reports operating system and hardware details. Review output before sharing it because it can reveal usernames, domain names, updates, and device information.

## List processes

tasklist displays running processes:

~~~bat
tasklist
tasklist /?
~~~

Use its filters only after reading help. Process names can be similar, and a process may host several services. Do not assume a process is safe to stop just because its name is unfamiliar.

## Stop a process carefully

taskkill can request termination of a process:

~~~bat
taskkill /?
~~~

Read the help and identify the exact process before using taskkill. Avoid force termination unless you understand the risk: unsaved work may be lost and system components may become unstable. Never copy a process ID from an unrelated example; process IDs change each time programs start.

## Start programs

The start command opens a program or document using Windows shell behavior:

~~~bat
start notepad
start "" "C:\cmd-practice\notes.txt"
~~~

The first quoted argument after start is treated as a window title. An empty title string is included in the second example so the path is parsed as the target. Paths with spaces should be quoted.

## Exercises

1. Which command identifies the current account?
2. Which command lists running processes?
3. Why review systeminfo before posting it publicly?
4. What is a risk of force-ending a process?
5. Why is an empty quoted title sometimes used with start?

### Answers

1. whoami.
2. tasklist.
3. It may expose usernames, device names, domain details, and update information.
4. Unsaved work can be lost and applications or Windows may become unstable.
5. start treats the first quoted value as a window title.

## Challenge: Create a small system report

Save a report containing the OS version and computer name in your practice folder.

### Sample answer

~~~bat
cd /d "C:\cmd-practice"
(
  echo Computer:
  hostname
  echo Windows:
  ver
) > system-summary.txt
type system-summary.txt
~~~

Check the destination and review the report before sharing it. This intentionally writes only a small text report in the scratch directory.

## References

- [Microsoft Learn: systeminfo](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/systeminfo)
- [Microsoft Learn: tasklist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/tasklist)
- [Microsoft Learn: taskkill](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/taskkill)
- [Microsoft Learn: start](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/start)
- [Microsoft Learn: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)