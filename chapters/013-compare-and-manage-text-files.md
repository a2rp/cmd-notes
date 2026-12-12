# 013. Compare and Manage Text Files

## Read, paginate, sort, and copy text

type prints a file to the console:

~~~bat
type notes.txt
type notes.txt | more
~~~

more displays long output one screen at a time. sort orders lines:

~~~bat
sort names.txt
sort names.txt /o sorted-names.txt
~~~

Check sort /? for option placement on your Windows version. The /o destination writes a new output file; do not choose the input file as the output unless the command documentation guarantees safe behavior.

copy duplicates files. For combining plain text files, copy /b can concatenate bytes, but it does not understand encodings or repair missing line endings. Inspect the result before relying on it.

## Compare files

fc compares files and reports differences:

~~~bat
fc original.txt revised.txt
fc /n original.txt revised.txt
~~~

/n includes line numbers for text comparisons. Binary files can be compared too, but the output and purpose differ. A difference report does not explain which version is correct; review the changed lines.

comp is another comparison command, primarily useful for byte-oriented comparisons. Use fc for readable text differences and read comp /? before using it.

## Edit text from CMD?

The old COPY CON pattern can create a file from typed console input:

~~~bat
copy con sample.txt
First line
Second line
^Z
~~~

At the end, press Ctrl+Z and then Enter to finish input. This method is awkward and encoding-sensitive. A text editor is often a better choice for substantial content. Commands in this chapter inspect or copy text; they are not a substitute for a proper editor.

## Encoding and line endings

CMD tools were designed around legacy console encodings and may not handle every Unicode file consistently. If characters look corrupted, check the file encoding, active code page, and the tool’s capabilities. Do not resave important files blindly; retain a backup before conversion.

## Exercises

1. Which command prints a text file?
2. Which command reports differences between two text files?
3. What is the effect of sort?
4. Why can copy /b produce awkward text results?
5. What does Ctrl+Z do in the COPY CON example?

### Answers

1. type.
2. fc.
3. It orders lines; it does not understand their meaning.
4. It joins bytes without fixing encoding or line-ending issues.
5. It signals the end of typed input in that console workflow.

## Challenge: Compare two small drafts

Create two short sample text files with one changed line, then compare them and inspect the reported difference.

### Sample answer

~~~bat
echo apples> first.txt
echo pears>> first.txt
echo apples> second.txt
echo peaches>> second.txt
fc /n first.txt second.txt
~~~

The report should identify the changed line. Perform this in a scratch folder and do not overwrite valuable files.

## References

- [Microsoft Learn: type](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/type)
- [Microsoft Learn: fc](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/fc)
- [Microsoft Learn: sort](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sort)
- [Microsoft Learn: more](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/more)