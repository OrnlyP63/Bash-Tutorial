# Module 8 — Running Scripts on Mac

[← System & Environment](07-system-environment.md) | [Appendix →](appendix.md)

> **Level:** All levels
> **Time:** 20–30 minutes

---

## Five ways to run a script

```mermaid
flowchart TD
    A["You have script.sh"] --> B{"Goal?"}
    B -->|"Run it once, right now"| C["bash script.sh"]
    B -->|"Run without typing bash"| D["chmod +x script.sh\nthen ./script.sh"]
    B -->|"Run from anywhere"| E["Install on PATH\ncp to ~/.local/bin/"]
    B -->|"Short alias"| F["alias in ~/.zshrc"]
    B -->|"Set env vars or load functions"| G["source script.sh"]
    B -->|"Run on a schedule"| H["crontab -e"]
```

---

## Method 1 — `bash script.sh`

```bash
bash ~/scaffold_claude.sh myproject
```

- Simplest — no setup needed
- File does not need execute permission
- Shell reads the file and runs it line by line
- Works from any directory if you give the full path

Use this for: one-off scripts, scripts you just downloaded.

---

## Method 2 — `./script.sh`

```bash
chmod +x scaffold_claude.sh     # give execute permission (one time only)
./scaffold_claude.sh myproject  # run it
```

The `./` means "in the current directory." Without `./`, the shell searches PATH — and won't find a script sitting in the current folder.

When you run `./script.sh`, the OS reads the **shebang line** to decide which interpreter to use:

```bash
#!/usr/bin/env bash    # use whatever bash is on PATH
#!/bin/bash            # use this specific bash (avoid on Mac — it's ancient)
#!/usr/bin/env python3 # a Python script can use this too
```

Use this for: scripts in a project directory, scripts you run often but haven't installed.

---

## Method 3 — Install on PATH (run from anywhere)

```bash
# 1. Create your personal bin directory
mkdir -p ~/.local/bin

# 2. Copy the script (drop the .sh extension to look like a real command)
cp scaffold_claude.sh ~/.local/bin/scaffold
chmod +x ~/.local/bin/scaffold

# 3. Add it to PATH (add this to ~/.zshrc if not already there)
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# 4. Now run from anywhere
scaffold myproject
```

Use this for: tools you built and use regularly across projects.

---

## Method 4 — Shell alias or function

**Alias** (simple rename):
```bash
# Add to ~/.zshrc
alias scaffold='bash ~/scaffold_claude.sh'

source ~/.zshrc

scaffold myproject      # same as: bash ~/scaffold_claude.sh myproject
```

**Function** (more powerful — can add logic):
```bash
# Add to ~/.zshrc
scaffold() {
  if [[ -z "${1:-}" ]]; then
    echo "Usage: scaffold <project-name>"
    return 1
  fi
  bash ~/scaffold_claude.sh "$1" && cd "$1"
  # creates the project AND automatically cd's into it
}

source ~/.zshrc

scaffold myproject      # creates project, then you're already inside it
```

> The function version with `&& cd "$1"` is the most ergonomic — after creating a project you're immediately inside it, ready to run `claude`.

Use this for: frequent personal tools where you want a short name and extra convenience.

---

## Method 5 — `source` (loads into current shell)

```bash
source scaffold_claude.sh
# or the shorthand:
. scaffold_claude.sh
```

This does NOT spawn a child process. It runs the script's commands directly in your current shell. This means:

- Any `export VAR=...` persists after the script finishes
- Any `cd /path` actually changes your directory
- Any functions defined in the script are available to use

```bash
# Example: activating a virtual environment
source .venv/bin/activate    # changes $PATH and $VIRTUAL_ENV in your shell
# After this, `python` points to .venv/bin/python in your current shell

# Example: loading helper functions
source lib/helpers.sh        # now all functions from helpers.sh are available
info "hello"                 # works because info() was defined in helpers.sh
```

**When NOT to use source:** If the script expects `$1` arguments or has `exit` statements — those will close your terminal.

---

## Mac-specific gotchas

### Bash version

Mac's built-in bash is **version 3.2 from 2007** (due to Apple's licensing disagreement with GPLv3). This means features like `${VAR,,}` (lowercase) and `mapfile` don't work.

```bash
/bin/bash --version
# GNU bash, version 3.2.57 (old!)

# Fix: install modern bash via Homebrew
brew install bash
bash --version
# GNU bash, version 5.x (good)

# Always use the shebang:
#!/usr/bin/env bash
# This finds the Homebrew bash if it's first on PATH
```

### `sed -i` difference

```bash
# Mac requires '' after -i
sed -i '' 's/old/new/g' file.txt    # Mac
sed -i 's/old/new/g' file.txt       # Linux

# Portable version that works on both:
if [[ "$OSTYPE" == "darwin"* ]]; then
  sed -i '' 's/old/new/g' file.txt
else
  sed -i 's/old/new/g' file.txt
fi
```

### `readlink -f` not available

```bash
readlink -f file    # Linux — resolves symlinks to full path
greadlink -f file   # Mac — install: brew install coreutils

# Or use Python (portable):
python3 -c "import os, sys; print(os.path.realpath(sys.argv[1]))" file
```

### Detecting which OS you're on

```bash
if [[ "$OSTYPE" == "darwin"* ]]; then
  echo "Mac"
elif [[ "$OSTYPE" == "linux-gnu"* ]]; then
  echo "Linux"
fi

# Or use uname:
OS=$(uname -s)    # Darwin on Mac, Linux on Linux
```

### Homebrew locations

```bash
# Apple Silicon Mac (M1/M2/M3):
/opt/homebrew/bin

# Intel Mac:
/usr/local/bin

# Detect:
brew --prefix    # tells you the path
```

---

## Recommended setup for your Mac

This is the setup that makes all the tools in this tutorial work properly:

```bash
# 1. Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Install modern bash
brew install bash

# 3. Install useful tools
brew install shellcheck       # lint bash scripts
brew install ripgrep          # fast grep (rg)
brew install htop             # better process viewer
brew install ncdu             # disk usage explorer
brew install coreutils        # GNU tools (greadlink, gfind, etc.)
brew install tldr             # practical man pages

# 4. Create your personal bin directory
mkdir -p ~/.local/bin

# 5. Add to ~/.zshrc
cat >> ~/.zshrc << 'EOF'
# Personal bin directory
export PATH="$HOME/.local/bin:$PATH"

# Homebrew (Apple Silicon — adjust if Intel Mac)
eval "$(/opt/homebrew/bin/brew shellenv)"

# Handy aliases
alias ll='ls -la'
alias gs='git status'
alias gd='git diff'

# Scaffold function (auto-cd after creating)
scaffold() {
  bash ~/scaffold_claude.sh "$1" && cd "$1"
}
EOF

# 6. Reload
source ~/.zshrc

# 7. Verify
which bash          # should show /opt/homebrew/bin/bash (not /bin/bash)
which shellcheck    # should show a path
rg --version        # should show ripgrep version
```

---

## Exercises

1. Run `scaffold_claude.sh` all three ways: `bash script.sh`, `./script.sh` (after chmod), and as an installed command on PATH.
2. Add the `scaffold` function to your `~/.zshrc` and verify it creates a project AND cd's into it.
3. Run `bash --version`. If it shows 3.2, install modern bash via Homebrew.
4. Run `shellcheck scaffold_claude.sh` — fix any warnings.
5. Add `alias ll='ls -la'` to your `~/.zshrc`. Reload and verify `ll` works.

---

## Summary

| Method | Command | When to use |
|--------|---------|-------------|
| Direct | `bash script.sh` | One-off run, no setup |
| Executable | `chmod +x` then `./script.sh` | In-project script |
| On PATH | Copy to `~/.local/bin/`, add to PATH | Personal tool |
| Alias | `alias name='bash ~/script.sh'` in `~/.zshrc` | Short name |
| Function | `fn() { bash ~/script.sh "$@" && cd "$1"; }` | Name + extra logic |
| Source | `source script.sh` | Load vars/functions into shell |
| Schedule | `crontab -e` | Run automatically |

[← System & Environment](07-system-environment.md) | [Appendix →](appendix.md)
