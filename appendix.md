# Appendix — Complete Command Reference

[← Running Scripts on Mac](08-running-scripts-mac.md) | [← README](README.md)

> Every command covered in this tutorial, in one place.
> Use `Ctrl-F` to search.

---

## Navigation & reading

| Command | Description | Common flags / notes |
|---------|-------------|----------------------|
| `pwd` | Print working directory | |
| `cd path` | Change directory | `cd ~` home, `cd -` previous, `cd ..` up |
| `ls` | List files | `-l` long, `-a` hidden, `-h` sizes, `-R` recursive |
| `cat file` | Print entire file | Avoid on large files |
| `less file` | Scroll through file | `q` quit, `/` search, `G` end, `g` top |
| `head file` | First lines of file | `-n 20` first 20 lines |
| `tail file` | Last lines of file | `-n 20` last 20, `-f` follow (live) |
| `wc file` | Count | `-l` lines, `-w` words, `-c` bytes |
| `file name` | Identify file type | |
| `stat name` | File metadata | size, permissions, timestamps |
| `clear` | Clear the screen | or `Ctrl-L` |

---

## File management

| Command | Description | Common flags / notes |
|---------|-------------|----------------------|
| `touch file` | Create empty file or update timestamp | `touch a.txt b.txt` |
| `mkdir dir` | Create directory | `-p` create parents |
| `cp src dst` | Copy file | `-r` recursive, `-v` verbose, `-i` interactive |
| `mv src dst` | Move or rename | `-v` verbose, `-i` ask before overwrite |
| `rm file` | Delete file | `-r` recursive, `-f` force — no undo |
| `rmdir dir` | Delete empty directory | |
| `find path` | Find files | `-name`, `-type`, `-mtime`, `-size`, `-delete` |
| `find . -name "*.py"` | Find Python files | |
| `find . -type d` | Find directories | |
| `find . -mtime -1` | Modified in last 24h | |
| `find . -size +10M` | Larger than 10MB | |
| `find . -name "*.py" -delete` | Find and delete | |
| `which cmd` | Find command in PATH | |
| `whereis cmd` | All locations of command | |
| `locate name` | Fast index-based find | `mdfind -name` on Mac |
| `rg "pattern"` | Search file contents | `--type py`, `-n`, `-i`, `-l` |
| `ln -s target link` | Create symlink | |
| `readlink link` | Show where symlink points | `-f` resolve fully (Linux) |
| `open file` | Open in default app | Mac only |
| `xdg-open file` | Open in default app | Linux only |

---

## Permissions

| Command | Description | Example |
|---------|-------------|---------|
| `chmod 755 file` | rwxr-xr-x | scripts, directories |
| `chmod 644 file` | rw-r--r-- | regular files |
| `chmod 600 file` | rw------- | secrets, SSH keys |
| `chmod 700 dir` | rwx------ | private directories |
| `chmod +x file` | add execute for everyone | `chmod +x script.sh` |
| `chmod -w file` | remove write | |
| `chmod u+x file` | add execute for owner only | |
| `chmod go-r file` | remove read from group and other | |
| `chown user file` | change owner | |
| `chown user:group file` | change owner and group | |
| `chown -R user dir/` | change recursively | |
| `ls -la` | show permissions | |
| `sudo cmd` | run as root | `sudo chmod`, `sudo chown` |

### chmod quick decoder

| Octal | Binary | rwx meaning |
|-------|--------|-------------|
| 7 | 111 | read + write + execute |
| 6 | 110 | read + write |
| 5 | 101 | read + execute |
| 4 | 100 | read only |
| 0 | 000 | no permissions |

---

## Bash scripting syntax

| Syntax | Description | Example |
|--------|-------------|---------|
| `#!/usr/bin/env bash` | Shebang | First line of every script |
| `set -euo pipefail` | Safety defaults | After shebang |
| `VAR="value"` | Set variable | No spaces around `=` |
| `"$VAR"` | Use variable (always quote) | `echo "$NAME"` |
| `"${VAR}"` | Use variable with braces | `echo "${NAME}!"` |
| `"${VAR:-default}"` | Default if unset/empty | `"${1:-myproject}"` |
| `"${VAR:?msg}"` | Error if unset | `"${DB:?required}"` |
| `"${#VAR}"` | String length | |
| `"${VAR#prefix}"` | Strip shortest prefix | |
| `"${VAR##prefix}"` | Strip longest prefix | |
| `"${VAR%suffix}"` | Strip shortest suffix | |
| `"${VAR%%suffix}"` | Strip longest suffix | |
| `"${VAR/old/new}"` | Replace first match | |
| `"${VAR//old/new}"` | Replace all matches | |
| `$(cmd)` | Command substitution | `DATE=$(date)` |
| `$1 $2 $3` | Positional arguments | `$1` = first argument |
| `$@` | All arguments | Always quote: `"$@"` |
| `$#` | Argument count | `[[ $# -lt 1 ]]` |
| `$?` | Last exit code | `echo $?` |
| `$0` | Script name | `$(basename "$0")` |
| `$$` | Current process ID | |
| `[[ -f file ]]` | File exists (regular) | |
| `[[ -d dir ]]` | Directory exists | |
| `[[ -e path ]]` | Path exists (any type) | |
| `[[ -x file ]]` | File is executable | |
| `[[ -z "$V" ]]` | Empty string | |
| `[[ -n "$V" ]]` | Non-empty string | |
| `[[ "$A" == "$B" ]]` | String equal | |
| `[[ $A -eq $B ]]` | Number equal | |
| `[[ $A -gt $B ]]` | Number greater than | |
| `[[ $A -lt $B ]]` | Number less than | |
| `[[ C1 && C2 ]]` | AND | |
| `[[ C1 \|\| C2 ]]` | OR | |
| `[[ ! C ]]` | NOT | |
| `if [[ ]]; then ... fi` | Conditional | |
| `for x in list; do ... done` | For loop | |
| `for ((i=0;i<5;i++)); do ... done` | C-style loop | |
| `while [[ ]]; do ... done` | While loop | |
| `while IFS= read -r line; do ... done < file` | Read file line by line | |
| `break` | Exit loop | |
| `continue` | Next iteration | |
| `fn() { ... }` | Define function | |
| `local VAR="val"` | Function-local variable | |
| `return 0` | Return from function | |
| `source file` / `. file` | Load file into shell | |
| `exit 0` | Exit success | |
| `exit 1` | Exit error | |

---

## Pipes & redirection

| Syntax | Description |
|--------|-------------|
| `cmd1 \| cmd2` | Pipe stdout of cmd1 to stdin of cmd2 |
| `cmd > file` | Write stdout to file (overwrite) |
| `cmd >> file` | Append stdout to file |
| `cmd 2> file` | Write stderr to file |
| `cmd > file 2>&1` | Write stdout and stderr to file |
| `cmd > /dev/null` | Discard stdout |
| `cmd 2>/dev/null` | Discard stderr |
| `cmd > /dev/null 2>&1` | Discard all output |
| `cmd < file` | Feed file to stdin |
| `cmd \| tee file` | Write to file AND show on screen |
| `diff <(cmd1) <(cmd2)` | Process substitution |

---

## Text processing

| Command | Description | Common flags |
|---------|-------------|-------------|
| `grep "pattern" file` | Search for lines matching pattern | `-i` case-insensitive, `-n` line numbers, `-r` recursive, `-v` invert, `-l` filenames only, `-c` count, `-E` regex, `-A/-B/-C` context lines |
| `rg "pattern"` | ripgrep — faster grep | `--type py`, `-n`, `-i`, `-l`, `--hidden` |
| `sed 's/old/new/g'` | Replace text (stream) | `/g` global, `/i` case-insensitive |
| `sed -i '' 's/old/new/g'` | Replace in file (Mac) | `-i ''` required on Mac |
| `sed -i 's/old/new/g'` | Replace in file (Linux) | |
| `sed '/pattern/d'` | Delete matching lines | |
| `sed -n '5,10p'` | Print lines 5–10 | |
| `awk '{print $1}'` | Print first field | `$NF` = last field, `NR` = line number |
| `awk -F: '{print $1}'` | Custom delimiter | |
| `awk 'NR==5'` | Print line 5 | |
| `awk '{sum+=$1} END{print sum}'` | Sum a column | |
| `sort` | Sort lines | `-n` numeric, `-r` reverse, `-u` unique, `-k2` by column 2 |
| `uniq` | Remove adjacent duplicates | `-c` count, `-d` only duplicates |
| `cut -d: -f1` | Extract column | `-d` delimiter, `-f` field, `-c` characters |
| `tr 'a-z' 'A-Z'` | Translate characters | `-d` delete, `-s` squeeze |
| `xargs` | Build commands from stdin | `-n1` one per line, `-I{}` placeholder, `-P4` parallel |
| `wc -l` | Count lines | `-w` words, `-c` bytes |
| `head -n 10` | First 10 lines | |
| `tail -n 10` | Last 10 lines | `-f` follow |

---

## Here-docs

| Syntax | Variables expand? | Tab stripping? |
|--------|-------------------|---------------|
| `cat > file << EOF` | yes | no |
| `cat > file << 'EOF'` | no | no |
| `cat > file <<- EOF` | yes | leading tabs |
| `cat > file <<- 'EOF'` | no | leading tabs |
| `cat >> file << 'EOF'` | no | no (appends) |
| `sudo tee file << 'EOF'` | no | no (as root) |
| `VAR=$(cat << 'EOF' ...)` | no | no (into variable) |

---

## System & environment

| Command | Description | Notes |
|---------|-------------|-------|
| `env` | Show all environment variables | |
| `printenv VAR` | Show one variable | |
| `export VAR=val` | Set env variable for child processes | |
| `echo $PATH` | Show PATH | `tr ':' '\n'` for one per line |
| `source ~/.zshrc` | Reload shell config | or `. ~/.zshrc` |
| `which cmd` | Find command on PATH | |
| `command -v cmd` | Check if command exists (scriptable) | returns 0 if found |
| `ps aux` | List all processes | |
| `ps aux \| grep name` | Find processes by name | |
| `pgrep name` | Get PID by name | |
| `top` | Live process monitor | `q` quit |
| `htop` | Better live monitor | `brew install htop` |
| `kill PID` | Send SIGTERM | graceful shutdown |
| `kill -9 PID` | Send SIGKILL | force kill |
| `pkill name` | Kill by process name | |
| `killall name` | Kill all by name | |
| `lsof -i :8080` | Find process on port | |
| `jobs` | List background jobs | |
| `fg` | Foreground most recent job | `fg %2` for job 2 |
| `bg` | Background suspended job | |
| `cmd &` | Run in background | |
| `nohup cmd &` | Run ignoring hangup | survives logout |
| `df -h` | Disk space (all filesystems) | |
| `du -sh dir/` | Directory size | |
| `du -sh * \| sort -rh` | Sort items by size | |
| `ssh user@host` | Connect to remote server | `-p` port, `-i` key |
| `ssh-keygen -t ed25519` | Generate SSH key pair | |
| `ssh-copy-id user@host` | Copy public key to server | |
| `scp file user@host:~/` | Copy file to remote | `-r` for directory |
| `rsync -av src/ user@host:~/dst/` | Sync to remote | `--delete` to mirror |
| `crontab -e` | Edit cron jobs | |
| `crontab -l` | List cron jobs | |

---

## Running scripts (Mac)

| Method | Command | Requires |
|--------|---------|---------|
| Direct interpreter | `bash script.sh` | Nothing |
| Execute bit | `./script.sh` | `chmod +x` first |
| From anywhere | `scaffold` | Copied to `~/.local/bin/`, on PATH |
| Alias | Add to `~/.zshrc` | `source ~/.zshrc` |
| Load into shell | `source script.sh` | Nothing |
| Scheduled | Entry in `crontab -e` | |

---

## Error handling

| Pattern | Description |
|---------|-------------|
| `set -euo pipefail` | Exit on error, unset var, pipe failure |
| `trap 'cleanup' EXIT` | Run on any exit |
| `trap 'echo "line $LINENO"' ERR` | Run on error |
| `cmd \|\| true` | Allow command to fail |
| `cmd \|\| exit 1` | Fail with error |
| `if ! cmd; then ... fi` | Handle failure explicitly |
| `$?` | Exit code of last command |

---

## Mac vs Linux quick reference

| Thing | Mac | Linux |
|-------|-----|-------|
| Home directory | `/Users/yourname` | `/home/yourname` |
| Default shell | `zsh` | `bash` |
| Shell config | `~/.zshrc` | `~/.bashrc` |
| Package manager | `brew` | `apt` / `dnf` / `pacman` |
| Bash version | 3.2 built-in (install 5.x) | usually 5.x |
| `sed -i` in-place | `sed -i ''` (needs `''`) | `sed -i` |
| `readlink -f` | needs `greadlink` (brew coreutils) | built-in |
| Open in GUI | `open file` | `xdg-open file` |
| Clipboard copy | `echo x \| pbcopy` | `echo x \| xclip` |
| Clipboard paste | `pbpaste` | `xclip -o` |
| Fast find | `mdfind -name file` | `locate file` |
| Detect OS | `$OSTYPE == "darwin*"` | `$OSTYPE == "linux-gnu*"` |
| Homebrew bin | `/opt/homebrew/bin` (M1/M2/M3) | n/a |
| `top` sort | press `o` | `M` memory, `P` CPU |
| Cron log | `log show --predicate 'process == "cron"'` | `/var/log/syslog \| grep cron` |

---

## Keyboard shortcuts

| Shortcut | What it does |
|----------|-------------|
| `Tab` | Autocomplete |
| `Tab Tab` | Show all completions |
| `↑` `↓` | Scroll history |
| `Ctrl-R` | Search history |
| `Ctrl-C` | Kill current command |
| `Ctrl-Z` | Suspend current command |
| `Ctrl-D` | End of input / close shell |
| `Ctrl-L` | Clear screen |
| `Ctrl-A` | Move cursor to start of line |
| `Ctrl-E` | Move cursor to end of line |
| `Ctrl-W` | Delete previous word |
| `!!` | Repeat last command |
| `!$` | Last argument of previous command |
| `sudo !!` | Re-run last command with sudo |

[← Running Scripts on Mac](08-running-scripts-mac.md) | [← README](README.md)
