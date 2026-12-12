# 005. Navigate with CD and Drive Commands

## Basic navigation

Use cd, also called chdir, to display or change the current directory:

~~~bat
cd
cd ..
cd \
cd "C:\Users\Asha\cmd-practice"
~~~

With no argument, cd displays the current directory. cd .. moves to the parent. cd \ moves to the root of the current drive. A quoted absolute path changes directly to that folder. If the folder does not exist, CMD reports an error and remains in the previous location.

## Change drives correctly

Typing D: switches to the current directory remembered for drive D. To switch to a specific directory on that drive, use:

~~~bat
cd /d D:\Projects\Demo
~~~

The /d switch changes both drive and directory. This is usually the clearest command in a script when the target may be on another drive.

## Check each step

Use cd to verify your location and dir to inspect the contents. Tab completion can help complete folder names: type the start of a path and press Tab. Pressing Tab again cycles through matches on many CMD setups. Quoting remains important when a path has spaces; inspect the completed command before pressing Enter.

## Temporary navigation with PUSHD and POPD

pushd saves the current location and moves to another one. popd returns to the saved location:

~~~bat
pushd "C:\cmd-practice\data"
cd
popd
cd
~~~

This is useful in batch files that need to work in another folder and then restore the caller’s location. Nested pushd calls form a stack, so use matching popd commands. pushd can also handle UNC network paths by assigning a temporary drive letter in typical CMD environments; success depends on network access.

## Relative navigation

If you are in C:\Work, then cd Demo enters C:\Work\Demo. From there, cd ..\Reports changes to C:\Work\Reports. A relative destination is interpreted from the current directory, not from the location where you found a script.

## Troubleshooting

- “The system cannot find the path specified”: check spelling and parent folders with dir.
- A drive switch appears to stay on the wrong folder: use cd /d.
- A folder name contains spaces: quote the complete path.
- A network path fails: check the server name, network connection, and access rights.
- popd returns somewhere surprising: inspect the sequence of pushd calls.

## Exercises

1. What does cd .. do?
2. How do you move to the root of the current drive?
3. How do you switch to D:\Work\Demo from drive C?
4. What are pushd and popd for?
5. Does cd Reports use an absolute path?

### Answers

1. It moves to the parent directory.
2. Run cd \.
3. Run cd /d D:\Work\Demo.
4. pushd saves the current location and changes directory; popd restores the saved location.
5. No. It is relative to the current directory.

## Challenge: Visit a folder and return

Move from your practice folder to a different existing folder, inspect it, and return without retyping the original full path.

### Sample answer

~~~bat
pushd "C:\Windows"
dir
popd
cd
~~~

This lists the Windows folder and restores the starting location. For a safer exercise, choose another harmless folder.

## Key ideas

- cd changes the working directory; cd /d also changes drives.
- Relative destinations depend on where you are now.
- pushd and popd provide temporary, stack-based navigation.
- Verify your location before changing files.

## References

- [Microsoft Learn: cd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cd)
- [Microsoft Learn: pushd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pushd)
- [Microsoft Learn: popd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/popd)