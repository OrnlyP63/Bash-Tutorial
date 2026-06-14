# Module 6 — Production Scripts

[← Pipes & Text Processing](05-pipes-text-processing.md) | [Next: System & Environment →](07-system-environment.md)

> **Level:** Advanced
> **Time:** 60–90 minutes

---

## What makes a script "production quality"

A production script is one you can share, run overnight, or hand to someone else without fear.

| Concern | Tool |
|---------|------|
| Silently continues after errors | `set -euo pipefail` |
| Leaves temp files on crash | `trap` cleanup |
| No colour feedback | ANSI colour functions |
| No --help or --verbose flags | `getopts` |
| Has obvious bugs you didn't notice | `shellcheck` |
| Hard to verify behaviour | `bats` tests |

---

## Error handling

### set -euo pipefail

Already covered in module 4, but worth repeating — it's the foundation:

```bash
#!/usr/bin/env bash
set -euo pipefail
#      │││
#      ││└── pipefail: if any command in a pipe fails, the pipe fails
#      │└─── u: treat unset variables as errors
#      └──── e: exit immediately on any non-zero exit code
```

### Allowing failures selectively

```bash
# Sometimes a command failing is OK
grep "pattern" file.txt || true        # don't exit if not found
rm file.txt 2>/dev/null || true        # don't exit if file doesn't exist
uv sync >/dev/null 2>&1 || true       # don't exit if sync warns

# Or check explicitly
if ! grep -q "pattern" file.txt; then
  echo "Pattern not found — skipping"
fi
```

### trap — run code on events

```bash
# Syntax: trap 'commands' SIGNAL

# Print the line number when an error occurs
trap 'echo "Error on line $LINENO"' ERR

# Clean up temp files when script exits (even on error)
TMPDIR=$(mktemp -d)
trap 'rm -rf "$TMPDIR"' EXIT    # EXIT fires on every exit, error or not

# Multiple traps
trap 'echo "Error on line $LINENO"; cleanup' ERR
trap 'cleanup' EXIT

cleanup() {
  rm -rf "$TMPDIR"
  echo "Cleaned up."
}
```

**Error flow:**

```mermaid
flowchart TD
    A["set -euo pipefail\nscript starts"] --> B["Run command"]
    B --> C{"exit code?"}
    C -->|"0 — success"| D["Next command"]
    C -->|"non-zero"| E{"trap ERR\ndefined?"}
    E -->|"yes"| F["Run ERR handler\necho line number, cleanup"]
    E -->|"no"| G["Script exits immediately"]
    F --> G
    D --> H{"More commands?"}
    H -->|"yes"| B
    H -->|"no"| I["Script finishes normally"]
    I --> J["trap EXIT runs"]
    G --> J
```

### Full error-handling template

```bash
#!/usr/bin/env bash
set -euo pipefail

# Temp dir — auto-cleaned on exit
TMPDIR=$(mktemp -d)
trap 'rm -rf "$TMPDIR"; echo "Exited."' EXIT
trap 'echo "Error on line $LINENO"' ERR

# Check for required commands
for cmd in uv python3 git; do
  if ! command -v "$cmd" &>/dev/null; then
    echo "Error: $cmd is required but not installed"
    exit 1
  fi
done

echo "All checks passed"
```

---

## Colour output

ANSI escape codes add colour to terminal output:

```bash
# Colour variables
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
PURPLE='\033[0;35m'
CYAN='\033[0;36m'
NC='\033[0m'        # No Colour — always reset at the end

# Functions (the pattern from scaffold_claude.sh)
info()    { echo -e "${BLUE}[→]${NC} $*"; }
success() { echo -e "${GREEN}[✓]${NC} $*"; }
warn()    { echo -e "${YELLOW}[!]${NC} $*"; }
error()   { echo -e "${RED}[✗]${NC} $*" >&2; }   # errors go to stderr

# Usage
info "Creating project..."
success "Project ready!"
warn "uv not found, installing..."
error "Failed — check the logs"
```

**Full colour table:**

| Code | Colour | When to use |
|------|--------|-------------|
| `\033[0;30m` | Black | — |
| `\033[0;31m` | Red | Errors, failures |
| `\033[0;32m` | Green | Success, done |
| `\033[0;33m` | Yellow (dark) | — |
| `\033[1;33m` | Yellow (bright) | Warnings, attention |
| `\033[0;34m` | Blue | Info, progress |
| `\033[0;35m` | Purple | Debug |
| `\033[0;36m` | Cyan | Headers |
| `\033[0;37m` | White | — |
| `\033[1m` | Bold | Emphasis |
| `\033[0m` | Reset | Always use at end |

> Always end coloured text with `${NC}` (`\033[0m`). Without the reset, everything after stays coloured.

---

## Argument parsing with getopts

`getopts` parses flags like `-n name`, `-v`, `--help`:

```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
  echo "Usage: $(basename "$0") [-n name] [-v] [-h] <project>"
  echo ""
  echo "Options:"
  echo "  -n name   Override project name"
  echo "  -v        Verbose mode"
  echo "  -h        Show this help"
  exit 0
}

# Defaults
VERBOSE=0
NAME=""

# Parse flags
# The leading : in ":n:vh" enables silent error handling
# A : after a letter (n:) means it takes an argument
while getopts ":n:vh" opt; do
  case $opt in
    n) NAME="$OPTARG" ;;
    v) VERBOSE=1 ;;
    h) usage ;;
    :) echo "Option -$OPTARG requires an argument"; exit 1 ;;
    ?) echo "Unknown option: -$OPTARG"; usage ;;
  esac
done

# Remove parsed flags — leave positional arguments
shift $((OPTIND - 1))

# Now $1 is the first non-flag argument
PROJECT="${1:-}"
if [[ -z "$PROJECT" ]]; then
  echo "Error: project name required"
  usage
fi

[[ $VERBOSE -eq 1 ]] && echo "Verbose mode on"
echo "Project: $PROJECT"
[[ -n "$NAME" ]] && echo "Name override: $NAME"
```

```bash
# Usage:
./script.sh myproject           # basic
./script.sh -v myproject        # verbose
./script.sh -n "My App" proj    # with name override
./script.sh -h                  # help
```

**getopts reference:**

| Part | Meaning |
|------|---------|
| `":n:vh"` | leading `:` = silent mode; `n:` = -n takes argument; `v` `h` = flags only |
| `$OPTARG` | value passed to a flag with `:` (e.g. the `name` in `-n name`) |
| `$OPTIND` | index of next argument to process |
| `shift $((OPTIND-1))` | remove all parsed flags, leaving positional args |

---

## Debugging with shellcheck and bash -x

### shellcheck — static analysis

```bash
# Install
brew install shellcheck         # Mac
apt install shellcheck          # Linux

# Run
shellcheck script.sh
shellcheck -x script.sh         # also check sourced files
shellcheck -S warning script.sh # only show warnings and above
```

**Most common warnings and fixes:**

| Code | Problem | Wrong | Right |
|------|---------|-------|-------|
| SC2086 | Unquoted variable | `rm $FILE` | `rm "$FILE"` |
| SC2046 | Unquoted command sub | `ls $(pwd)` | `ls "$(pwd)"` |
| SC2006 | Backtick command sub | `` `date` `` | `$(date)` |
| SC2164 | cd without error check | `cd /path` | `cd /path \|\| exit` |
| SC2034 | Variable assigned but unused | — | remove or use it |
| SC2154 | Variable referenced unset | `$UNDEF` | set the variable |
| SC2196 | egrep deprecated | `egrep` | `grep -E` |

### bash -x — trace execution

```bash
# Trace the entire script
bash -x script.sh

# Or enable/disable inside the script
set -x    # start tracing here
cp file.txt backup.txt
mkdir newdir
set +x    # stop tracing here

# Customise the trace prefix
export PS4='+ ${BASH_SOURCE}:${LINENO}: '
set -x
# Shows:  + script.sh:42: cp file.txt backup.txt
```

### bash -n — syntax check only

```bash
bash -n script.sh      # check syntax without running anything
```

---

## Testing with bats-core

```bash
# Install
brew install bats-core    # Mac
# or: npm install -g bats

# tests/test_scaffold.bats
@test "creates project directory" {
  run bash scaffold_claude.sh testproj
  assert_success
  [ -d "testproj" ]
  rm -rf testproj
}

@test "fails without argument" {
  run bash scaffold_claude.sh
  assert_failure
  assert_output --partial "Usage:"
}

@test "CLAUDE.md is created" {
  run bash scaffold_claude.sh testproj
  assert_success
  [ -f "testproj/CLAUDE.md" ]
  rm -rf testproj
}

# Run all tests
bats tests/
bats tests/test_scaffold.bats    # specific file
```

---

## Putting it all together — production template

```bash
#!/usr/bin/env bash
# =============================================================================
# myscript.sh — does something useful
# Usage: ./myscript.sh [-v] [-h] <argument>
# =============================================================================
set -euo pipefail

# ── colours ──────────────────────────────────────────────────────────────────
GREEN='\033[0;32m'; YELLOW='\033[1;33m'; BLUE='\033[0;34m'; RED='\033[0;31m'; NC='\033[0m'
info()    { echo -e "${BLUE}[→]${NC} $*"; }
success() { echo -e "${GREEN}[✓]${NC} $*"; }
warn()    { echo -e "${YELLOW}[!]${NC} $*"; }
error()   { echo -e "${RED}[✗]${NC} $*" >&2; }

# ── cleanup ───────────────────────────────────────────────────────────────────
TMPDIR=$(mktemp -d)
trap 'rm -rf "$TMPDIR"' EXIT
trap 'error "Failed on line $LINENO"' ERR

# ── usage ─────────────────────────────────────────────────────────────────────
usage() {
  echo "Usage: $(basename "$0") [-v] [-h] <argument>"
  echo "  -v   Verbose"
  echo "  -h   Help"
  exit 0
}

# ── flags ─────────────────────────────────────────────────────────────────────
VERBOSE=0
while getopts ":vh" opt; do
  case $opt in
    v) VERBOSE=1 ;;
    h) usage ;;
    ?) error "Unknown: -$OPTARG"; usage ;;
  esac
done
shift $((OPTIND - 1))

# ── validate ──────────────────────────────────────────────────────────────────
[[ $# -lt 1 ]] && { error "Argument required"; usage; }
ARG="$1"

# ── main ──────────────────────────────────────────────────────────────────────
info "Starting with: $ARG"
[[ $VERBOSE -eq 1 ]] && info "Verbose mode on"

# ... your logic here ...

success "Done!"
```

---

## Exercises

1. Add `trap 'echo "Cleaning up..."; rm -rf "$TMPDIR"' EXIT` to a script. Verify it fires even when you `Ctrl-C`.
2. Add `-v` and `-h` flags to your scaffold script using `getopts`.
3. Run `shellcheck` on `scaffold_claude.sh` and fix any SC2086 warnings (unquoted variables).
4. Add `bash -x` tracing to a 5-line script and study the output to understand the execution order.
5. Write one bats test that verifies your scaffold creates a `pyproject.toml` file.

---

## Summary

| Tool | Command / Pattern |
|------|-------------------|
| Safe defaults | `set -euo pipefail` |
| Cleanup on exit | `trap 'rm -rf "$TMP"' EXIT` |
| Error location | `trap 'echo "line $LINENO"' ERR` |
| Allow failure | `cmd \|\| true` |
| Colour info | `echo -e "${BLUE}[→]${NC} $*"` |
| Parse flags | `while getopts ":n:vh" opt; do ... done` |
| Lint script | `shellcheck script.sh` |
| Trace execution | `bash -x script.sh` |
| Syntax check | `bash -n script.sh` |
| Test scripts | `bats tests/` |

[← Pipes & Text Processing](05-pipes-text-processing.md) | [Next: System & Environment →](07-system-environment.md)
