# 021. Encoding, Code Pages, and Special Characters

## Text has an encoding

A text file stores bytes. An encoding describes how those bytes represent characters. Older Windows tools often use a local code page; newer tools commonly use UTF-8. If a file is read with a different encoding than the one used to write it, accented letters or symbols can appear incorrectly.

CMD displays the active console code page with:

~~~bat
chcp
~~~

You can change the active page for the current console session. For example, code page 65001 is UTF-8 on supported modern Windows systems:

~~~bat
chcp 65001
~~~

This affects console input/output behavior; it does not automatically convert existing files, change every program's encoding, or guarantee that every legacy utility handles UTF-8 correctly. A new CMD session may use a different setting.

## Diagnose mojibake carefully

If text appears wrong:

1. Keep an unchanged copy of the original file.
2. Identify how the file was encoded, if known.
3. Check the console code page with chcp.
4. Test a harmless copy with a tool that supports the intended encoding.
5. Compare the result in a text editor that displays its encoding.

Do not repeatedly resave an important file under guessed encodings. Each conversion can lose information.

## Special characters in commands

CMD reserves characters such as &, |, <, >, %, ^, and parentheses in certain contexts. Quoting helps with spaces but does not make every metacharacter literal in every command. In batch files, percent signs and delayed-expansion exclamation marks also need special care.

When you need to display a special character, consult the command's syntax and test with echo in a scratch session. The caret can escape many special characters in CMD, but behavior changes in batch files, inside parentheses, and after multiple parsing passes. Avoid hand-building commands from untrusted text.

## Line endings and console fonts

Text files may use different line endings; legacy tools can display or process them differently. A font may also lack a glyph even when the file encoding is correct. Distinguish encoding problems from missing font support and from incorrect bytes.

## Exercises

1. What does chcp display?
2. Does changing to code page 65001 convert existing files?
3. What should you do before experimenting with an uncertain encoding?
4. Name three CMD metacharacters.
5. Can a missing font glyph look like an encoding issue?

### Answers

1. The active console code page.
2. No. It changes console input/output behavior, not existing file bytes.
3. Preserve an unchanged backup.
4. For example &, |, and >.
5. Yes. Encoding and font support are different causes of display problems.

## Challenge: Inspect the active code page

Display the current code page, switch to UTF-8 for the current console, and display it again.

### Sample answer

~~~bat
chcp
chcp 65001
chcp
~~~

If a program behaves differently afterwards, open a new console or restore the previous code page. Test with disposable text, not an important document.

## References

- [Microsoft Learn: chcp](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/chcp)
- [Microsoft Learn: command shell overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/command-shell-overview)