# Module 7 — System & Environment

[← Production Scripts](06-production-scripts.md) | [Next: Running Scripts on Mac →](08-running-scripts-mac.md)

> **Level:** Intermediate to Advanced
> **Time:** 45–60 minutes

---

## Environment variables

Variables that any process can read — programs, scripts, sub-shells:

```bash
# See all environment variables
env
printenv

# See one specific variable
echo $HOME
echo $USER
echo $SHELL
printenv PATH

# Built-in variables
echo $HOME       # /Users/you — your home directory
echo $USER       # you — your username
echo $SHELL      # /bin/zsh — your current shell
echo $PWD        # current directory (same as pwd)
echo $OLDPWD     # previous directory (what cd - uses)
echo $OSTYPE     # darwin21 on Mac, linux-gnu on Linux
echo $HOSTNAME   # your computer's name
```

### Setting variables

```bash
# Temporary — only for this command
MYVAR=hello env | grep MYVAR

# For current shell session (lost when terminal closes)
export MYVAR="hello"

# Permanent — add to your config file
echo 'export MYVAR="hello"' >> ~/.zshrc
source ~/.zshrc
```

### The PATH variable

PATH is a colon-separated list of directories the shell searches for commands:

```bash
echo $PATH
# /opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin

echo $PATH | tr ':' '\n'    # one directory per line
```

```mermaid
flowchart TD
    A["You type: scaffold"] --> B["Shell checks\n/opt/homebrew/bin/scaffold"]
    B -->|"not found"| C["Checks\n/usr/local/bin/scaffold"]
    C -->|"not found"| D["Checks\n/usr/bin/scaffold"]
    D -->|"not found"| E["Checks\n~/.local/bin/scaffold"]
    E -->|"found"| F["Run it"]
    E -->|"not found"| G["command not found"]
```

**Add a directory to PATH:**
```bash
# Add to ~/.zshrc (permanent)
export PATH="$HOME/.local/bin:$PATH"
# Prepend — your tools take priority over system ones

source ~/.zshrc    # reload now
```

---

## Config files

| File | Shell | When it runs |
|------|-------|-------------|
| `~/.zshrc` | zsh | Every interactive zsh shell (Mac default) |
| `~/.bashrc` | bash | Every interactive bash shell |
| `~/.bash_profile` | bash | Login shell only |
| `~/.profile` | sh/bash | Login shell, any POSIX shell |

> **Mac quirk:** Terminal.app opens a login shell, reading `~/.bash_profile` instead of `~/.bashrc`. Since Mac now defaults to zsh, put everything in `~/.zshrc`.

```bash
# What to put in ~/.zshrc:
export PATH="$HOME/.local/bin:$PATH"    # add your bin dir
export EDITOR="vim"                     # default text editor
alias ll='ls -la'                       # shortcuts
alias gs='git status'

# Reload your config without restarting terminal
source ~/.zshrc
```

---

## Processes

```bash
# See running processes
ps aux                         # all processes, detailed
ps aux | grep python           # find python processes
ps aux | grep -v grep          # exclude the grep itself

# Interactive process viewers
top                            # built-in (q to quit, k to kill)
htop                           # better (brew install htop)

# Find a process's PID
pgrep python                   # PID of processes named python
pidof python3                  # Linux — same idea
```

### Killing processes

```bash
kill 12345                     # graceful — sends SIGTERM (process can clean up)
kill -9 12345                  # force — sends SIGKILL (immediate, no cleanup)
kill -15 12345                 # same as kill (SIGTERM is signal 15)

pkill python                   # kill by name
pkill -9 python                # force kill by name
killall python                 # kill all processes named python (Mac/Linux)

# Find and kill a process on a port
lsof -i :8080                  # find what's using port 8080
kill $(lsof -ti :8080)         # kill it
```

### Background and foreground

```bash
command &                      # run in background, get your prompt back
jobs                           # list background jobs
fg                             # bring most recent background job to foreground
fg %2                          # bring job number 2 to foreground
bg                             # resume a suspended job in background
bg %2                          # resume job 2 in background

# Ctrl-Z suspends the foreground process
# Then bg to run in background, or fg to resume foreground

# Run in background and keep running after you log out
nohup command &
nohup command > output.log 2>&1 &    # with logging
```

---

## Disk and storage

```bash
# Disk space
df -h                          # disk space on all filesystems
df -h /                        # disk space on root filesystem

# Directory sizes
du -sh mydir/                  # size of a directory
du -sh */                      # size of each item in current directory
du -sh * | sort -rh | head -10  # top 10 largest items

# Find large files
find . -size +100M -type f
find . -size +1G -type f

# Interactive disk explorer
brew install ncdu               # Mac
ncdu ~                         # explore home directory interactively
```

---

## SSH — connecting to remote servers

### Basic connection

```bash
ssh user@hostname              # connect by hostname or IP
ssh user@192.168.1.10          # connect by IP
ssh -p 2222 user@hostname      # custom port
ssh -i ~/.ssh/mykey user@host  # use a specific key
```

### Generate SSH keys (do this once)

```bash
ssh-keygen -t ed25519 -C "your@email.com"
# Creates two files:
#   ~/.ssh/id_ed25519       ← private key (never share this)
#   ~/.ssh/id_ed25519.pub   ← public key (safe to share)

# Permissions must be correct or SSH refuses to use them
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

### Copy your key to a server

```bash
ssh-copy-id user@hostname
# Appends your public key to ~/.ssh/authorized_keys on the server
# After this, you can log in without a password
```

### Transfer files

```bash
# scp — simple copy
scp file.txt user@host:~/             # local to remote home dir
scp user@host:~/file.txt .            # remote to local
scp -r mydir/ user@host:~/mydir/      # directory

# rsync — smarter (only transfers changes)
rsync -av mydir/ user@host:~/mydir/   # -a=archive -v=verbose
rsync -av --delete mydir/ user@host:~/mydir/   # mirror exactly
rsync -av --progress mydir/ user@host:~/       # show progress
```

### SSH config file

Avoid typing long hostnames and options:

```bash
# ~/.ssh/config
Host myserver
    HostName 192.168.1.10
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
    Port 22

Host work
    HostName work.company.com
    User yourname
    ForwardAgent yes

# Now just:
ssh myserver
ssh work
scp file.txt myserver:~/
```

---

## Cron jobs — scheduling scripts

```bash
crontab -e      # open cron table in your editor (creates if missing)
crontab -l      # list your current cron jobs
crontab -r      # remove ALL cron jobs (careful — no confirmation)
```

### Crontab format

```
┌──── minute    (0–59)
│ ┌── hour      (0–23)
│ │ ┌─ day      (1–31)
│ │ │ ┌ month   (1–12)
│ │ │ │ ┌ weekday (0–7, both 0 and 7 = Sunday)
│ │ │ │ │
* * * * *  /path/to/command
```

| Expression | Meaning |
|-----------|---------|
| `* * * * *` | every minute |
| `0 * * * *` | every hour at :00 |
| `0 9 * * *` | every day at 9am |
| `0 9 * * 1` | every Monday at 9am |
| `*/5 * * * *` | every 5 minutes |
| `0 0 1 * *` | first day of every month at midnight |
| `@reboot` | once on system startup |
| `@daily` | once a day at midnight |
| `@hourly` | once an hour |

### Cron best practices

```bash
# Always use full paths — PATH is not set in cron
0 9 * * 1  /bin/bash /Users/you/scaffold_claude.sh autoresearch >> /tmp/scaffold.log 2>&1

# Log both stdout and stderr
* * * * *  /usr/local/bin/mycommand >> /tmp/mylog.log 2>&1

# Test your command manually first
/bin/bash /Users/you/myscript.sh   # verify this works before adding to cron

# See cron output on Mac
log show --predicate 'process == "cron"' --last 1h
```

---

## Mac vs Linux differences

| Thing | Mac | Linux |
|-------|-----|-------|
| Config file | `~/.zshrc` | `~/.bashrc` |
| Add PATH | `export PATH="$HOME/.local/bin:$PATH"` in `~/.zshrc` | same in `~/.bashrc` |
| Homebrew bin | `/opt/homebrew/bin` (Apple Silicon) or `/usr/local/bin` (Intel) | `/usr/local/bin` (manually installed) |
| `top` | press `o` to sort, `q` to quit | `M` for memory, `P` for CPU, `q` quit |
| `htop` | `brew install htop` | `apt install htop` |
| `lsof -i :8080` | built-in | built-in |
| SSH config | `~/.ssh/config` | `~/.ssh/config` |
| Cron | `crontab -e` | `crontab -e` |
| Cron log | `log show --predicate 'process == "cron"'` | `/var/log/syslog \| grep cron` |

---

## Exercises

1. Print your PATH one directory per line: `echo $PATH | tr ':' '\n'`
2. Add `~/.local/bin` to your PATH permanently. Create a test script there and verify you can run it from anywhere.
3. Run `ps aux | grep <your_username>` — find all processes you own.
4. Open a script in the background: `sleep 60 &`. Then `jobs`, `fg`, then `Ctrl-C`.
5. Generate an SSH key pair: `ssh-keygen -t ed25519 -C "test"`. Check the permissions with `ls -la ~/.ssh/`.
6. Add a cron job that appends the current date to `/tmp/crontest.log` every minute: `* * * * * date >> /tmp/crontest.log`. Wait 2 minutes, then `cat /tmp/crontest.log`. Then remove it with `crontab -e`.

---

## Summary

| Topic | Command |
|-------|---------|
| See all env vars | `env` or `printenv` |
| See PATH | `echo $PATH \| tr ':' '\n'` |
| Add to PATH | `export PATH="$HOME/.local/bin:$PATH"` in `~/.zshrc` |
| Reload config | `source ~/.zshrc` |
| List processes | `ps aux` |
| Kill by PID | `kill 12345` |
| Kill by name | `pkill name` |
| Background run | `command &` |
| Keep after logout | `nohup command &` |
| Disk space | `df -h` |
| Dir size | `du -sh dir/` |
| SSH connect | `ssh user@host` |
| Generate SSH key | `ssh-keygen -t ed25519` |
| Copy to server | `scp file.txt user@host:~/` |
| Sync to server | `rsync -av src/ user@host:~/dst/` |
| Edit cron | `crontab -e` |

[← Production Scripts](06-production-scripts.md) | [Next: Running Scripts on Mac →](08-running-scripts-mac.md)
