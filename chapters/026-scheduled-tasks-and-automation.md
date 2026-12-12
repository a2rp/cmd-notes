# 026. Scheduled Tasks and Automation

## What Task Scheduler does

Task Scheduler runs programs or scripts when a trigger occurs, such as a time or sign-in. schtasks is the command-line interface for querying and managing scheduled tasks. A scheduled task may run when no console is visible, so a mistake can repeat unattended.

Start with read-only inspection:

~~~bat
schtasks /Query
schtasks /Query /FO LIST /V
schtasks /?
~~~

Verbose output can reveal account names, task paths, and command arguments. Review it before sharing.

## Understand a task definition

A task has a name, trigger, action, account context, and optional conditions or settings. Before creating one, answer:

- What exact program will run?
- What arguments will it receive?
- What working directory does it need?
- Which account runs it, and with what privileges?
- How often will it run?
- How will you disable or remove it?

A relative script path may resolve differently when Task Scheduler runs it. Use a verified absolute path and a dedicated log location.

## Creating, running, and deleting tasks

schtasks supports /Create, /Run, /Change, and /Delete. These operations change system configuration or start programs. Learn the syntax with schtasks /? and the appropriate Microsoft documentation. Do not experiment on a work-managed computer or create a recurring task without understanding its trigger.

A task-creation command needs correctly quoted values for task name and action. If the action contains spaces, nested quoting matters. Test the target script manually first. Avoid running it with highest privileges unless necessary.

## Safer automation practice

- Prefer a one-time, harmless task over a recurring task during learning.
- Use a script that only displays a message or writes to a scratch log.
- Record the task name so it can be found and disabled.
- Query the task after creation and verify its action and trigger.
- Confirm that any account credentials and data are handled appropriately.
- Review startup behavior and failure conditions before enabling unattended work.

## Exercises

1. What parts make up a scheduled task?
2. Which schtasks action queries tasks without changing them?
3. Why can a relative script path fail when scheduled?
4. Why are recurring tasks risky to test casually?
5. What should you record after creating a task?

### Answers

1. A name, trigger, action, account context, and settings.
2. /Query.
3. The task can start in a different working directory than your interactive CMD session.
4. They can repeatedly run with no visible console and make repeated changes.
5. Its task name, action, trigger, account context, and removal or disable procedure.

## Challenge: Plan a harmless one-time task

Write down a task name, a one-time trigger, and a harmless action such as opening Notepad. Do not create it yet. Explain how you would query it and remove it afterward.

### Sample answer

~~~text
Name: CMDNotesDemo
Trigger: one time, at a chosen future time
Action: notepad.exe
Verification: schtasks /Query /TN CMDNotesDemo /V
Cleanup: review schtasks /Delete /TN CMDNotesDemo help before removal
~~~

This is a design exercise. It avoids creating an unattended task on your device.

## References

- [Microsoft Learn: schtasks](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks)
- [Microsoft Learn: Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page)