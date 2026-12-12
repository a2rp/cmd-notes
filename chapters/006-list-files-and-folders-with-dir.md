# 006. List Files and Folders with DIR

## Start with a listing

dir displays files and folders in the current directory:

~~~bat
dir
dir "C:\cmd-practice"
~~~

You can give dir a folder path or a file pattern. Listing is read-only: it does not create or delete entries. The default output includes names, sizes, dates, and a total. Read the summary to tell whether the folder is empty or whether more entries exist than fit on screen.

## Useful switches

~~~bat
dir /b
dir /a
dir /a:d
dir /a:-d
dir /o:n
dir /s
~~~

- /b prints a bare list of names.
- /a includes entries with selected attributes; hidden and system items can be included.
- /a:d shows directories; /a:-d excludes directories.
- /o:n orders by name.
- /s searches the named folder and its subfolders.

A recursive /s listing can produce a great deal of output. Start in a small practice directory rather than scanning a whole drive.

## Patterns and output

~~~bat
dir *.txt
dir report?.csv
dir /b *.md
~~~

The asterisk matches zero or more characters; the question mark matches one character. A pattern selects matching names in the listed directory unless recursion is requested. If there is no match, CMD indicates that no files were found.

To save a listing, redirect it to a file in your scratch folder:

~~~bat
dir /b > file-list.txt
type file-list.txt
~~~

A single > replaces an existing output file; >> appends. Check the output target first. If file-list.txt already exists, the example overwrites it.

## More inspection options

dir /t:w displays write times, and /t:c displays creation times where available. dir /q can show an owner when permissions allow. dir /x can display short names on file systems that support them. Combine options only after checking dir /? so you know the syntax on your Windows version.

## Exercises

1. Which switch gives a names-only listing?
2. How do you list only directories?
3. What does *.txt match?
4. What is the drawback of dir /s C:\?
5. Does dir /b > files.txt leave an existing files.txt unchanged?

### Answers

1. /b.
2. Use /a:d.
3. Names ending in .txt in the selected directory.
4. It can produce enormous output and take a long time; use a narrow practice folder.
5. No. > overwrites it. Choose a new name or use >> when appending is intended.

## Challenge: Create a sorted listing

Create a names-only listing of Markdown files in a practice folder, sorted by name, and save it as markdown-files.txt in that folder.

### Sample answer

~~~bat
cd /d "C:\cmd-practice"
dir /b /o:n *.md > markdown-files.txt
type markdown-files.txt
~~~

If no Markdown files exist, create harmless sample files first. Confirm that the output file is in the practice folder.

## Key ideas

- dir is a read-only way to inspect folders and matching filenames.
- /b, /a, /o, and /s control listing format, attributes, order, and recursion.
- Wildcards select groups of names.
- Redirection can overwrite, so verify output destinations.

## References

- [Microsoft Learn: dir](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dir)
- [Microsoft Learn: wildcards](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wildcard)