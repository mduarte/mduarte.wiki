# Useful Git commands

### Undo last commit and redo

    1. $ git commit ...
    2. $ git reset --soft HEAD~1
    3. << edit files as necessary >>
    4. $ git add ....
    5. $ git commit -C ORIG_HEAD

1) `--soft` - if you want to keep your changes
   `--hard HEAD^` - if you don't care about keeping the changes you made

5) Commit the changes, reusing the old commit message. reset copied the old head to `.git/ORIG_HEAD`; commit with `-c ORIG_HEAD` will open an editor, which initially contains the log message from the old commit and allows you to edit it. If you do not need to edit the message, use the -C option instead.


### Merge files with different line endings
Sometimes when merging files with different EOL, git seems to fail to normalize EOL using the auto.crlf setting. The solution was to re-add the problematic files to the index.

1. `git merge master --no-commit -Xignore-space-at-eol`
  - This will merge the master with your branch but will ignore the EOL differences. It won't create a commit even if it can merge everything because we need to do something else before creating the commit
2. `git status`
  - If there are any conflict files at this point, resolve the conflicts and add those files to the index.
3. ```git diff --name-only `git log --merge -1 --format=%H` | xargs git rm --cached```
  - This will remove the from the index the files that have changes since the last commit.
4. `git add .`
  - Add the files back to the index. Now, and only now will git normalize the EOL for some of those files.
5. `git commit -m ...`