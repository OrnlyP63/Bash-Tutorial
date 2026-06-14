# Module 2 — File Management

[← Terminal Basics](01-terminal-basics.md) | [Next: Permissions →](03-permissions-chmod.md)

> **Level:** Beginner
> **Time:** 30–45 minutes

---

## Creating files and directories

```bash
touch file.txt            # create empty file (or update timestamp if exists)
touch a.txt b.txt c.txt   # create multiple files at once
touch {one,two,three}.txt # brace expansion — creates one.txt two.txt three.txt

mkdir mydir               # create directory
mkdir -p a/b/c            # create nested directories in one go (no error if exists)
mkdir -p project/{src,tests,docs}  # create multiple subdirectories at once
```

> **`mkdir -p` is your friend.** Without `-p`, mkdir fails if the parent doesn't exist. With `-p`, it creates the entire path. Used constantly in scripts.

---

## Deleting files and directories

```bash
rm file.txt               # delete a file
rm a.txt b.txt            # delete multiple files
rm *.txt                  # delete all .txt files in current directory
rm -r mydir/              # delete a directory and everything inside it
rm -rf mydir/             # same, without asking for confirmation
rmdir mydir/              # delete an EMPTY directory only (safer)
```

> **Warning:** `rm` has no recycle bin. Files are gone immediately. There is no undo.
> Never run `rm -rf /` or `rm -rf ~` — those delete your entire filesystem or home directory.

**Safer deletion on Mac:**
```bash
brew install trash
trash file.txt            # moves to Trash instead of deleting permanently
```

---

## Copying files

```bash
cp file.txt copy.txt           # copy file to new name
cp file.txt ~/backups/         # copy file into a directory
cp -r mydir/ newdir/           # copy directory recursively
cp -v file.txt copy.txt        # verbose — shows what was copied
cp -i file.txt copy.txt        # interactive — asks before overwriting
cp -u file.txt copy.txt        # only copy if source is newer (update)
```

---

## Moving and renaming

```bash
mv file.txt newname.txt         # rename a file
mv file.txt ~/projects/         # move to a directory
mv mydir/ ~/projects/           # move a directory
mv -v file.txt dest/            # verbose
mv -i file.txt dest/            # ask before overwriting
```

> `mv` is both move and rename. If the destination is a directory, it moves into it. If it's a new filename, it renames.

**Rename multiple files (loop pattern):**
```bash
# Rename all .txt files to .md
for f in *.txt; do
  mv "$f" "${f%.txt}.md"
done

# Always quote "$f" — handles filenames with spaces
```

---

## Finding files

### find — search by properties

```bash
find .                          # list everything from current directory
find . -name "*.py"             # by name (glob pattern)
find . -name "*.py" -type f     # files only (not directories)
find . -type d                  # directories only
find . -name "__pycache__" -type d   # directory with specific name
find . -mtime -1                # modified in last 24 hours
find . -mtime +7                # modified more than 7 days ago
find . -size +10M               # files larger than 10MB
find . -size +1k -size -1M      # between 1KB and 1MB

# Find and act on results
find . -name "*.pyc" -delete            # find and delete
find . -name "*.py" | xargs wc -l      # count lines in all .py files
find . -name "*.log" -exec rm {} \;    # delete each match (slower than -delete)
```

### which — find a command

```bash
which python3               # /usr/bin/python3
which bash                  # /bin/bash
which uv                    # /Users/you/.cargo/bin/uv
```

### locate — fast system-wide search

```bash
locate myfile.txt           # fast (uses index, not real-time)
sudo updatedb               # update the index (Linux)
# Mac: Spotlight indexes files automatically, mdfind uses it:
mdfind -name "scaffold"     # Mac Spotlight from terminal
```

### ripgrep — search file contents

```bash
# Install: brew install ripgrep
rg "def hello"              # search all files for "def hello"
rg "def hello" --type py    # only in Python files
rg "TODO" -n                # with line numbers
rg "error" -i               # case insensitive
rg "pattern" src/           # in specific directory
```

> `rg` (ripgrep) searches file **contents**, not names. `find` searches file names. Both are essential.

---

## Symlinks

A symlink is a pointer — a file that points to another file or directory.

```bash
ln -s /path/to/real/target   link-name    # create symlink
ln -s ~/projects/myapp       ~/Desktop/myapp   # desktop shortcut to project

ls -la                       # symlinks show as:
# lrwxr-xr-x  1 you  staff  25 May 27 10:00 myapp -> /Users/you/projects/myapp

readlink link-name           # print where symlink points
readlink -f link-name        # resolve full path (Linux)
# Mac: brew install coreutils → greadlink -f link-name
```

**Hard link vs symlink:**

| | Symlink | Hard link |
|---|---------|-----------|
| Created with | `ln -s target link` | `ln target link` |
| Points to | A path | The actual file data (inode) |
| If original deleted | Becomes broken (dangling) | Still works |
| Works across filesystems | Yes | No |
| Shows with `ls -la` | `link -> target` | Looks like a regular file |
| Common use | Shortcuts, `~/.local/bin` tricks | Rarely needed manually |

```bash
# Common developer use: make python3 available as python
ln -s /opt/homebrew/bin/python3 ~/.local/bin/python
```

---

## Mac vs Linux differences

| Operation | Mac | Linux |
|-----------|-----|-------|
| `find` | mostly same | GNU find has more options |
| `locate` | `mdfind -name` | `locate` (install `mlocate`) |
| Open in GUI | `open file.txt` | `xdg-open file.txt` |
| Trash instead of rm | `trash file` (brew) | `gio trash file` |
| `readlink -f` | needs `greadlink` (brew coreutils) | built-in |
| `cp -a` (archive) | works | works |
| Disk usage | `du -sh` | `du -sh` |

---

## Exercises

1. Create this structure in one command: `mkdir -p ~/practice/{src,tests,docs}`
2. Create 5 files: `touch ~/practice/src/{a,b,c,d,e}.py`
3. Copy `a.py` to `a_backup.py`, then move it into `tests/`.
4. Find all `.py` files under `~/practice`: `find ~/practice -name "*.py"`
5. Find files modified in the last hour: `find ~/practice -mmin -60`
6. Create a symlink: `ln -s ~/practice ~/Desktop/practice_link`, then `ls -la ~/Desktop` to see it.
7. Delete the symlink: `rm ~/Desktop/practice_link` (this removes the link, not the original).

---

## Summary

| Task | Command |
|------|---------|
| Create file | `touch file.txt` |
| Create directory | `mkdir -p path/to/dir` |
| Delete file | `rm file.txt` |
| Delete directory | `rm -r mydir/` |
| Copy | `cp src dst` |
| Copy directory | `cp -r src/ dst/` |
| Move / rename | `mv src dst` |
| Find by name | `find . -name "*.py"` |
| Find command location | `which cmd` |
| Search file contents | `rg "pattern"` |
| Create symlink | `ln -s target link` |

[← Terminal Basics](01-terminal-basics.md) | [Next: Permissions →](03-permissions-chmod.md)
