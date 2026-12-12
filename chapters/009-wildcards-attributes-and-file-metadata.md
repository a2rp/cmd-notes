# 009. Wildcards, Attributes, and File Metadata

## Wildcard patterns

The asterisk matches zero or more characters; question mark matches one character:

~~~bat
dir *.txt
dir report?.csv
dir data-*.log
~~~

These patterns are useful for inspecting groups of files. They can also affect many files when used with copy, move, or deletion commands. Preview every pattern with dir first and work only in a test directory.

## File attributes

Windows files can have attributes such as read-only, hidden, and system. Use attrib to inspect attributes:

~~~bat
attrib "C:\cmd-practice\notes.txt"
attrib "C:\cmd-practice\*.txt"
~~~

The output uses letters such as R for read-only, H for hidden, S for system, and A for archive. You can change basic attributes with + or -:

~~~bat
attrib +r "C:\cmd-practice\notes.txt"
attrib -r "C:\cmd-practice\notes.txt"
attrib +h "C:\cmd-practice\sample.txt"
attrib -h "C:\cmd-practice\sample.txt"
~~~

These alter metadata, not the file's contents. Do not change system or application files while learning. Changing the hidden or system attribute does not provide security; it only affects ordinary display behavior.

## Dates, sizes, and ownership

dir shows names, sizes, and timestamps. Use /t:w for write time or /t:c for creation time where supported. /a can include hidden entries, /q may show the owner, and /s includes subdirectories. These options help investigate a folder but can generate long output, so narrow the path.

File timestamps can change when files are copied or modified. They are clues, not a guaranteed audit history. Ownership and access details are governed by file-system permissions, not merely the visible attributes.

## Safe sequence

1. Use cd to enter a scratch folder.
2. Run dir /a and attrib to inspect.
3. Change one harmless test file's attribute.
4. Check again with attrib and dir.
5. Restore the original attribute.

## Exercises

1. What does *.log match?
2. Which letter commonly indicates read-only?
3. Does the hidden attribute encrypt a file?
4. Which dir switch includes hidden entries?
5. Why should a wildcard be previewed before a change?

### Answers

1. Names ending in .log in the selected folder.
2. R.
3. No. It affects ordinary visibility, not confidentiality.
4. /a includes entries by attribute; use dir /a for a broad listing.
5. To confirm which exact names the pattern will affect.

## Challenge: Mark and restore a sample file

Create a harmless sample file, inspect its attributes, mark it read-only, inspect again, then restore its original writable state.

### Sample answer

~~~bat
cd /d "C:\cmd-practice"
echo sample> attributes-demo.txt
attrib attributes-demo.txt
attrib +r attributes-demo.txt
attrib attributes-demo.txt
attrib -r attributes-demo.txt
~~~

Use a file created specifically for this exercise. Do not apply the commands to system or project files.

## References

- [Microsoft Learn: attrib](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/attrib)
- [Microsoft Learn: dir](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir)
- [Microsoft Learn: wildcards](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wildcard)