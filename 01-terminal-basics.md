# Module 1 — Terminal Basics

[← README](README.md) | [Next: File Management →](02-file-management.md)

> **Level:** Beginner — assumes you have never used a terminal before
> **Time:** 30–45 minutes

---

## What is the terminal?

The terminal is a text interface to your operating system. Instead of clicking icons, you type commands.

- **Mac:** open `Terminal.app` (Spotlight → Terminal) or install [iTerm2](https://iterm2.com)
- **Linux:** your distro's built-in terminal emulator

Inside the terminal runs a **shell** — the program that reads your commands and runs them.

```
Terminal window  (the glass — what you see)
└── Shell        (the program reading your commands)
    └── Commands (programs the shell runs for you)
```

Mac's default shell since 2019 is **zsh**. Scripts use **bash**. They're similar but not identical — this tutorial covers both.

---

## The prompt

When the terminal is ready, you see a prompt:

```
you@macbook ~ %          ← zsh prompt (Mac default)
you@server:~$            ← bash prompt (Linux typical)
```

- `you` — your username
- `macbook` / `server` — computer name
- `~` — current directory (`~` means your home directory)
- `%` or `$` — end of prompt, type here

---

## Navigation

### Where am I?

```bash
pwd
# /Users/you/projects
# pwd = print working directory
```

### What's here?

```bash
ls                   # list files in current directory
ls -l                # long format — shows permissions, size, date
ls -a                # show hidden files (names starting with .)
ls -la               # combine: long format + hidden files
ls -lh               # long format + human-readable sizes (KB, MB)
ls ~/projects        # list a specific directory
```

Sample output of `ls -la`:
```
drwxr-xr-x   8 you  staff   256 May 27 10:00 .
drwxr-xr-x  42 you  staff  1344 May 26 09:00 ..
-rw-r--r--   1 you  staff   412 May 27 10:00 .zshrc
drwxr-xr-x   4 you  staff   128 May 27 09:30 projects
-rw-r--r--   1 you  staff  2048 May 27 10:00 readme.md
│            │  │    │       │                └── name
│            │  │    │       └── size in bytes
│            │  │    └── group
│            │  └── owner
│            └── number of links
└── permissions (explained in module 3)
```

### Moving around

```bash
cd projects           # go into projects/ directory
cd ..                 # go up one level
cd ../..              # go up two levels
cd ~                  # go to your home directory (always works)
cd -                  # go back to previous directory
cd /                  # go to root of filesystem
```

### Paths explained

```
/                              ← root of the entire filesystem
├── Users/                     ← Mac only
│   └── you/                   ← your home directory = ~
│       ├── projects/
│       │   └── myapp/         ← if you're here: pwd = /Users/you/projects/myapp
│       ├── Downloads/
│       └── .zshrc             ← hidden file (starts with .)
├── etc/                       ← system configuration
└── usr/
    └── local/
        └── bin/               ← where Homebrew installs commands
```

| Path type | Starts with | Example | Works from |
|-----------|-------------|---------|------------|
| Absolute | `/` | `/Users/you/projects` | anywhere |
| Relative | anything else | `projects/myapp` | current directory only |
| Home shortcut | `~` | `~/projects` | anywhere |

```bash
# These all mean the same thing (if you are you):
cd /Users/you/projects
cd ~/projects
# From inside /Users/you:
cd projects
```

---

## Reading files

```bash
cat file.txt            # print the whole file to screen
less file.txt           # scroll through the file
                        #   arrows or j/k to scroll
                        #   / to search, n for next match
                        #   q to quit
head file.txt           # first 10 lines (default)
head -n 20 file.txt     # first 20 lines
tail file.txt           # last 10 lines
tail -n 20 file.txt     # last 20 lines
tail -f log.txt         # follow — keep printing as file grows (Ctrl-C to stop)
wc -l file.txt          # count lines
wc -w file.txt          # count words
wc -c file.txt          # count bytes
```

> **Common mistake:** `cat` on a large file floods your terminal with thousands of lines. Use `less` for anything you're not sure about.

---

## Getting help

Every command has a manual:

```bash
man ls                  # manual for ls (q to quit)
man chmod               # manual for chmod
ls --help               # shorter help for most commands
```

For a friendlier summary, install `tldr`:
```bash
brew install tldr       # Mac
tldr ls                 # practical examples only
tldr chmod
```

Other help commands:
```bash
whatis ls               # one-line description
apropos permission      # find commands related to a topic
```

---

## Keyboard shortcuts

These work in any terminal and save enormous time:

| Shortcut | What it does |
|----------|-------------|
| `Tab` | Autocomplete — press once to complete, twice to see all options |
| `↑` `↓` | Scroll through previous commands |
| `Ctrl-C` | Kill the currently running command |
| `Ctrl-Z` | Pause/suspend the running command |
| `Ctrl-D` | Signal end of input / close the shell |
| `Ctrl-L` | Clear the screen (same as typing `clear`) |
| `Ctrl-R` | Search command history — type to filter |
| `Ctrl-A` | Move cursor to beginning of line |
| `Ctrl-E` | Move cursor to end of line |
| `Ctrl-W` | Delete the previous word |
| `!!` | Repeat the last command |
| `!$` | Last argument of the previous command |
| `!ls` | Repeat the last command that started with `ls` |

```bash
# Practical example of !$
cat /etc/hosts           # you read the file
sudo vim !$              # expands to: sudo vim /etc/hosts
```

---

## Command history

```bash
history                  # show all previous commands with numbers
history | grep chmod     # search history for chmod commands
!42                      # run command number 42 from history
```

Press `Ctrl-R` and start typing — the shell searches backwards through history. Keep pressing `Ctrl-R` for older matches. Press `Enter` to run, `Ctrl-G` to cancel.

---

## Mac vs Linux differences

| Thing | Mac | Linux |
|-------|-----|-------|
| Home directory | `/Users/yourname` | `/home/yourname` |
| Default shell | `zsh` | usually `bash` |
| Shell config | `~/.zshrc` | `~/.bashrc` |
| Package manager | `brew` (Homebrew) | `apt` / `dnf` / `pacman` |
| `ls` colours | `ls -G` | `ls --color` (usually alias'd) |
| Open file in GUI | `open file.txt` | `xdg-open file.txt` |
| Clipboard read | `pbpaste` | `xclip -o` or `xsel` |
| Clipboard write | `echo text \| pbcopy` | `echo text \| xclip` |

---

## Exercises

1. Open your terminal. Type `pwd`. Write down where you are.
2. Type `ls -la ~`. Find three hidden files (names starting with `.`).
3. Navigate to your Downloads folder. Run `ls -lh` and find the largest file.
4. Read the first 5 lines of `/etc/hosts`: `head -n 5 /etc/hosts`.
5. Press `Ctrl-R` and type `ls` — find a previous `ls` command and run it.
6. Type a long command, then use `Ctrl-A` and `Ctrl-E` to jump to start and end.

---

## Summary

| Concept | Command |
|---------|---------|
| Where am I | `pwd` |
| What's here | `ls -la` |
| Move around | `cd path` `cd ..` `cd ~` `cd -` |
| Read a file | `cat` `less` `head` `tail` |
| Count lines | `wc -l` |
| Get help | `man cmd` `cmd --help` `tldr cmd` |
| Kill a command | `Ctrl-C` |
| Autocomplete | `Tab` |
| Search history | `Ctrl-R` |

[← README](README.md) | [Next: File Management →](02-file-management.md)
