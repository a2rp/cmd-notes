# 024. User Permissions and Administrator Context

## Identify the current account

whoami displays the current identity. Add /groups to display group membership:

~~~bat
whoami
whoami /groups
~~~

This output can reveal account or organization information, so review it before sharing. Group membership is only one part of access control; a process may have different effective privileges depending on how it was launched.

## Standard and elevated processes

A standard CMD window runs with the current user's ordinary permissions. An elevated Command Prompt runs with administrative privileges after Windows authorization. Use elevation only for a task that specifically requires it. Running everything as administrator increases the impact of a typo or unsafe script.

If a command reports access denied, first verify that the path is correct and that you are authorized to access it. Do not try to bypass another person's or organization's restrictions.

## Inspect file permissions

icacls can display or modify access control lists:

~~~bat
icacls "C:\cmd-practice"
icacls "C:\cmd-practice\notes.txt"
~~~

The first examples inspect permissions. Modifying an ACL is more consequential: incorrect changes can lock users out or expose private data. Read icacls /? and understand inheritance before making changes. Practise any ACL changes only on a disposable folder you own.

## Ownership and access are distinct

A file may have attributes such as read-only, but access permissions are controlled separately. Being able to see a file does not necessarily mean you can modify it. Ownership, ACL entries, inherited permissions, application locks, and security software may all affect access.

## Exercises

1. Which command identifies the current account?
2. Why use an elevated window sparingly?
3. What does icacls display?
4. Does the read-only attribute replace permissions?
5. What should you do before changing an ACL?

### Answers

1. whoami.
2. Elevated commands can cause wider system or data changes if mistaken.
3. Access control list entries for files and folders.
4. No. File attributes and access-control permissions are different mechanisms.
5. Read the documentation, confirm authorization, and practise on disposable data.

## Challenge: Inspect, do not change, a practice folder ACL

Display the permissions of a folder you created, and note which entries are inherited or explicitly listed.

### Sample answer

~~~bat
icacls "C:\cmd-practice"
~~~

This is an inspection-only exercise. Do not add, remove, or reset permissions as part of this beginner challenge.

## References

- [Microsoft Learn: icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls)
- [Microsoft Learn: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami)
- [Microsoft Learn: runas](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/runas)