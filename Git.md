# Useful Git commands

### Undo last commit and redo

    1. $ git commit ...
    2. $ **git reset --soft HEAD~1**
    3. << edit files as necessary >>
    4. $ git add ....
    5. $ **git commit -C ORIG_HEAD**

1) `--soft` - if you want to keep your changes
   `--hard HEAD^` - if you don't care about keeping the changes you made
5) Commit the changes, reusing the old commit message. reset copied the old head to `.git/ORIG_HEAD`; commit with `-c ORIG_HEAD` will open an editor, which initially contains the log message from the old commit and allows you to edit it. If you do not need to edit the message, use the -C option instead.