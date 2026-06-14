# Bash & File Management — Complete Tutorial

> **Platform:** Mac and Linux (differences noted throughout)
> **Level:** All levels — beginner through production
> **Structure:** One file per topic — read in order or jump to what you need

---

## Modules

| # | File | Topic | Level |
|---|------|-------|-------|
| 1 | [01-terminal-basics.md](01-terminal-basics.md) | Navigation, reading files, keyboard shortcuts | Beginner |
| 2 | [02-file-management.md](02-file-management.md) | Create, copy, move, delete, find, symlinks | Beginner |
| 3 | [03-permissions-chmod.md](03-permissions-chmod.md) | rwx, numeric modes, chown, sudo | Beginner–Intermediate |
| 4 | [04-bash-scripting.md](04-bash-scripting.md) | Variables, arguments, conditionals, loops, functions, strings | Intermediate |
| 5 | [05-pipes-text-processing.md](05-pipes-text-processing.md) | Pipes, redirection, grep, sed, awk, here-docs | Intermediate |
| 6 | [06-production-scripts.md](06-production-scripts.md) | Error handling, colour output, getopts, shellcheck, testing | Advanced |
| 7 | [07-system-environment.md](07-system-environment.md) | PATH, processes, disk, SSH, cron | Intermediate–Advanced |
| 8 | [08-running-scripts-mac.md](08-running-scripts-mac.md) | bash vs source vs PATH, Mac quirks | All levels |
| A | [appendix.md](appendix.md) | Every command in one reference table | Reference |

---

## How to use this tutorial

**Complete beginner** — start at module 1 and read in order. Each module assumes the previous.

**Know some basics** — skim modules 1–2 for gaps, start seriously at module 3.

**Looking for something specific** — jump to the appendix first, find the command, then follow the link to the full explanation.

**Building scripts** — modules 4, 5, and 6 are the core. Read them in order.

---

## How bash runs a script

Before anything else — the mental model every module assumes:

```mermaid
flowchart TD
    A["You type: bash script.sh"] --> B["Shell finds bash in PATH"]
    B --> C{"How are you\nrunning it?"}
    C -->|"bash script.sh"| D["fork — new child\nprocess spawned"]
    C -->|"source script.sh"| E["No fork — runs in\nyour current shell"]
    D --> F["Child reads shebang\n#!/usr/bin/env bash"]
    F --> G["Executes each line\ntop to bottom"]
    G --> H["Child exits, returns\nexit code 0 or 1+"]
    E --> I["Variables and functions\npersist in your shell"]
```

> **Key rule:** `bash script.sh` — changes stay inside the child and disappear.
> `source script.sh` — changes stick in your shell session.

---

## Quick command map

| You want to… | Command | Module |
|---|---|---|
| Navigate directories | `cd`, `ls`, `pwd` | 1 |
| Read a file | `cat`, `less`, `head`, `tail` | 1 |
| Create/delete files | `touch`, `mkdir`, `rm` | 2 |
| Copy/move files | `cp`, `mv` | 2 |
| Find files | `find`, `which`, `rg` | 2 |
| Make a script runnable | `chmod +x` | 3 |
| Set permissions | `chmod 755`, `chmod 644` | 3 |
| Write a script | variables, `if`, loops, functions | 4 |
| Search text | `grep`, `rg` | 5 |
| Edit text in files | `sed`, `awk` | 5 |
| Write multi-line to a file | here-doc `<< 'EOF'` | 5 |
| Handle errors in scripts | `set -euo pipefail`, `trap` | 6 |
| Add flags to a script | `getopts` | 6 |
| Lint a script | `shellcheck` | 6 |
| Set environment variables | `export`, `PATH` | 7 |
| Manage processes | `ps`, `kill`, `jobs` | 7 |
| Connect to a server | `ssh`, `scp` | 7 |
| Schedule a script | `crontab` | 7 |
| Run a script on Mac | `bash`, `./`, PATH, alias | 8 |
