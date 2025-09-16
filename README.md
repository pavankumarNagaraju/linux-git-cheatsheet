# Linux + Git Command Cheat Sheet

> A quick reference guide for basic Linux and Git commands.

## Linux Commands
| Command | Description | Example |
|----------|-------------|---------|
| pwd | Print the current directory path you are in | pwd |
| ls | List files and directories. Common flags: `-l` (detailed view), `-a` (show hidden files), `-h` (human-readable sizes) | ls -lah |
| cd | Change directory. Use `cd -` to jump back, `cd ~` to go home | cd - |
| mkdir | Create one or more directories. Use `-p` to create parent directories if they don't exist | mkdir -p projects/demo |
| touch | Create an empty file | touch file.txt |
| cp | Copy files | cp a.txt b.txt |
| mv | Move or rename files | mv old.txt new.txt |
| rm | Remove files | rm file.txt |
| cat | Display file contents | cat file.txt |
| grep | Search text inside files | grep "hello" file.txt |

## Git Commands
| Command | Description | Example |
|----------|-------------|---------|
| git init | Initialize a Git repository | git init |
| git status | Check repo status | git status |
| git add | Stage changes | git add README.md |
| git commit | Save changes | git commit -m "message" |
| git branch | Create or list branches | git branch |
| git checkout | Switch branches | git checkout branch_name |
| git merge | Merge a branch into main | git merge branch_name |
| git push | Push changes to GitHub | git push origin main |


### touch
Creates an empty file or updates the timestamp.
Examples:
- `touch notes.txt`
- `touch -t 202501011200 file.txt`  # set specific timestamp (YYYYMMDDhhmm)

### cp
Copy files or directories. Useful flags: -r (recursive), -i (prompt), -v (verbose)
Examples:
- cp a.txt b.txt
- cp -r src/ backup/
- cp -iv report.pdf ~/Documents/

### mv
Move or rename files/directories. Use -i to prompt before overwrite, -v for verbose.
Examples:
- mv old.txt new.txt     # rename
- mv notes.txt docs/     # move into folder
- mv -iv *.png images/   # prompt+verbose

### cat
Concatenate/print files to stdout; combine files; quick preview.
Examples:
- cat README.md
- cat a.txt b.txt > combo.txt     # combine into new file
- cat -n README.md                # show line numbers

### grep
Search for patterns in files. Flags: -i (ignore case), -R (recursive), -n (line numbers)
Examples:
- grep 'TODO' README.md
- grep -Rin 'error' .        # recursive, case-insensitive, with line numbers
- grep -E 'foo|bar' file.txt # extended regex (alternation)

### find
Search for files and directories based on criteria.
Examples:
- find . -name 'file.txt'         # find a file by name
- find . -type d -name 'backup'   # find directories named 'backup'
- find . -size +10M               # find files larger than 10MB

### chmod
Change file permissions using symbolic or numeric modes.
Examples:
- chmod +x script.sh            # make script executable
- chmod 644 file.txt            # owner read/write, group & others read
- chmod -R 755 project/         # recursive change for directories

### git add
Stage changes for the next commit. Use '.' to stage all changes.
Examples:
- git add README.md            # stage a single file
- git add .                     # stage all changes in current folder
- git add -p                     # interactively stage hunks of a file

### git commit
Save staged changes as a snapshot in Git history.
Examples:
- git commit -m 'Initial commit'            # commit with message
- git commit -am 'Quick update'             # stage & commit tracked files in one step
- git commit --amend                        # edit last commit message or content

### git merge
Combine changes from another branch into the current one.
Examples:
- git merge feature-branch                # merge into current branch
- git merge --no-ff feature-branch        # keep merge history visible
- git merge --abort                        # cancel a merge in progress
