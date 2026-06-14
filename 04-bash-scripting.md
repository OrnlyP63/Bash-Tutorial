# Module 4 — Bash Scripting

[← Permissions](03-permissions-chmod.md) | [Next: Pipes & Text Processing →](05-pipes-text-processing.md)

> **Level:** Intermediate
> **Time:** 60–90 minutes

---

## Script structure

Every script starts the same way:

```bash
#!/usr/bin/env bash
# Line 1: the shebang — tells the OS which interpreter to use
# env bash finds the right bash on your PATH
# Safer than #!/bin/bash because Mac's built-in bash is ancient (v3.2)

set -euo pipefail
# set -e  ........... exit immediately if any command returns non-zero
# set -u  ........... treat unset variables as an error
# set -o pipefail .... if any command in a pipe fails, the whole pipe fails
```

Without `set -euo pipefail`, a script silently continues after errors. Most hard-to-find bugs come from missing this line.

**Minimal working script:**
```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Hello from bash"
```

Save as `hello.sh`, then:
```bash
chmod +x hello.sh
./hello.sh
```

---

## Variables

```bash
# Assignment — no spaces around =
NAME="world"
COUNT=42
IS_READY=true

# Using variables
echo "Hello $NAME"           # double quotes — variable expands
echo 'Hello $NAME'           # single quotes — literal, no expansion
echo "Hello ${NAME}!"        # braces needed when text immediately follows

# Command output into a variable
TODAY=$(date +%Y-%m-%d)      # $() captures command output
FILES=$(ls *.py | wc -l)     # chain commands

# Read-only
readonly VERSION="1.0.0"
```

**Common mistake — spaces around `=`:**
```bash
NAME = "world"    # ERROR: bash thinks NAME is a command
NAME="world"      # correct
```

### Safe variable defaults

```bash
echo "${VAR:-default}"        # use "default" if VAR is unset or empty
echo "${VAR:=default}"        # use "default" AND set VAR to it
echo "${VAR:?'VAR is required'}"  # exit with error message if unset
echo "${VAR:+substitute}"     # use "substitute" only if VAR IS set
```

```bash
# Practical: ensure a required env var exists
DB_URL="${DATABASE_URL:?'DATABASE_URL must be set'}"

# Practical: give a script argument a default
PROJECT="${1:-myproject}"
```

---

## Arguments

When you call `bash script.sh one two three`:

| Variable | Value | Description |
|----------|-------|-------------|
| `$0` | `script.sh` | Script name |
| `$1` | `one` | First argument |
| `$2` | `two` | Second argument |
| `$3` | `three` | Third argument |
| `$@` | `one two three` | All arguments (as separate words) |
| `$*` | `one two three` | All arguments (as one string) |
| `$#` | `3` | Number of arguments |
| `$?` | exit code | Exit code of last command |
| `$$` | PID | Current process ID |

```bash
#!/usr/bin/env bash
set -euo pipefail

if [[ $# -lt 1 ]]; then
  echo "Usage: $(basename "$0") <project-name>"
  exit 1
fi

PROJECT="$1"
echo "Creating: $PROJECT"
mkdir -p "$PROJECT"           # always quote — handles spaces in names
```

> **Always quote `"$1"`, `"$@"` etc.** Unquoted, a filename with spaces like `my project` becomes two separate arguments.

---

## Conditionals

### The test — `[[ ]]`

Always use `[[ ]]` in bash scripts. It's safer and more powerful than the old `[ ]`.

**File tests:**
```bash
[[ -f file.txt ]]     # file exists (and is a regular file)
[[ -d mydir ]]        # directory exists
[[ -e path ]]         # path exists (file OR directory)
[[ -L link ]]         # path is a symlink
[[ -r file ]]         # file is readable
[[ -w file ]]         # file is writable
[[ -x file ]]         # file is executable
[[ -s file ]]         # file exists and is non-empty
```

**String tests:**
```bash
[[ -z "$VAR" ]]               # empty string (zero length)
[[ -n "$VAR" ]]               # non-empty string
[[ "$A" == "$B" ]]            # equal
[[ "$A" != "$B" ]]            # not equal
[[ "$A" < "$B" ]]             # less than (alphabetical)
[[ "$STR" == *".py" ]]        # glob match (ends in .py)
[[ "$STR" =~ ^[0-9]+$ ]]      # regex match (all digits)
```

**Number tests:**
```bash
[[ $A -eq $B ]]    # equal
[[ $A -ne $B ]]    # not equal
[[ $A -lt $B ]]    # less than
[[ $A -le $B ]]    # less than or equal
[[ $A -gt $B ]]    # greater than
[[ $A -ge $B ]]    # greater than or equal
```

**Combining:**
```bash
[[ -f file.txt && -n "$VAR" ]]    # AND
[[ -f file.txt || -f file.md ]]   # OR
[[ ! -f file.txt ]]               # NOT
```

### if / elif / else

```bash
if [[ $# -eq 0 ]]; then
  echo "No arguments given"
elif [[ $# -eq 1 ]]; then
  echo "One argument: $1"
else
  echo "$# arguments given"
fi
```

```bash
# One-liner (when the body is short)
[[ -d output ]] || mkdir -p output      # create output/ if missing
[[ -f config.toml ]] && echo "found"   # print if file exists
```

---

## Loops

### for — over a list

```bash
# Fixed list
for name in alice bob charlie; do
  echo "Hello $name"
done

# Glob — all matching files
for f in *.py; do
  echo "Processing: $f"
done

# Directory contents
for dir in packages/*/; do
  echo "Package: $dir"
done

# Range of numbers
for i in {1..5}; do
  echo "Step $i"
done

# C-style
for ((i=0; i<5; i++)); do
  echo "Count: $i"
done
```

### for — over an array

```bash
FEATURES=(auth db api)

for feat in "${FEATURES[@]}"; do
  echo "Feature: $feat"
done

echo "Total: ${#FEATURES[@]}"    # length of array
echo "First: ${FEATURES[0]}"     # first element
```

> **Always use `"${FEATURES[@]}"` with quotes.** Without quotes, elements with spaces split into multiple words.

### while

```bash
# Condition-based
COUNT=0
while [[ $COUNT -lt 5 ]]; do
  echo "Count: $COUNT"
  ((COUNT++))
done

# Read lines from a file
while IFS= read -r line; do
  echo "Line: $line"
done < file.txt

# Read lines from a command
while IFS= read -r pkg; do
  echo "Package: $pkg"
done < <(find packages -name "*.toml")
```

### break and continue

```bash
for i in 1 2 3 4 5 6; do
  if [[ $i -eq 3 ]]; then continue; fi   # skip 3, go to next iteration
  if [[ $i -eq 6 ]]; then break; fi      # stop the loop at 6
  echo $i
done
# prints: 1 2 4 5
```

---

## Functions

```bash
# Define before you call it
greet() {
  echo "Hello, $1"
}

greet "world"     # Hello, world

# Local variables — don't leak outside the function
create_project() {
  local name="$1"           # local — only exists inside this function
  local path="$HOME/$name"
  mkdir -p "$path"
  echo "Created: $path"
}

# Return values — bash functions return exit codes (0=success, 1+=error)
is_installed() {
  command -v "$1" &>/dev/null    # returns 0 if found, 1 if not
}

if is_installed uv; then
  echo "uv is ready"
else
  echo "uv not found"
fi

# Capture function output with $()
get_timestamp() {
  date +%Y%m%d_%H%M%S
}
LOG="backup_$(get_timestamp).tar.gz"

# Source a file of functions (reuse across scripts)
source ./lib/helpers.sh    # loads all functions from helpers.sh
```

**The colour functions from scaffold_claude.sh:**
```bash
GREEN='\033[0;32m'
BLUE='\033[0;34m'
NC='\033[0m'    # No Colour — reset

info()    { echo -e "${BLUE}[→]${NC} $*"; }
success() { echo -e "${GREEN}[✓]${NC} $*"; }

info "Creating project..."     # prints:  [→] Creating project...
success "Done!"                # prints:  [✓] Done!
```

---

## String operations

```bash
VAR="hello_world_foo"

# Length
echo "${#VAR}"                # 15

# Case
echo "${VAR^^}"               # HELLO_WORLD_FOO  (uppercase)
echo "${VAR,,}"               # hello_world_foo  (lowercase, bash 4+)

# Strip prefix
echo "${VAR#hello_}"          # world_foo  (strip shortest matching prefix)
echo "${VAR##*_}"             # foo        (strip longest matching prefix)

# Strip suffix
echo "${VAR%_foo}"            # hello_world  (strip shortest matching suffix)
echo "${VAR%%_*}"             # hello        (strip longest matching suffix)

# Replace
echo "${VAR/world/earth}"     # hello_earth_foo  (replace first)
echo "${VAR//o/0}"            # hell0_w0rld_f00  (replace all)

# Substring: ${VAR:start:length}
echo "${VAR:6:5}"             # world  (from position 6, 5 chars)
echo "${VAR: -3}"             # foo    (last 3 chars — note the space)
```

**Practical example — extract feature name from a path:**
```bash
PATH_STR="packages/myfeature/src/myfeature/__init__.py"

# Extract "myfeature" from the path
feat="${PATH_STR#packages/}"       # myfeature/src/myfeature/__init__.py
feat="${feat%%/*}"                 # myfeature
echo "$feat"
```

---

## Exit codes

Every command returns an exit code. `0` = success. Anything else = failure.

```bash
ls file.txt
echo $?          # 0 if file exists, 1 if not

true             # always returns 0
false            # always returns 1

# Use exit codes in logic
if grep -q "pattern" file.txt; then
  echo "found"
fi

# Exit your script with a code
exit 0    # success
exit 1    # generic error
exit 2    # usage error (convention)
```

---

## Exercises

1. Write a script that takes a project name as `$1`. If no argument is given, print usage and exit 1. Otherwise create a directory and print success.
2. Write a loop that prints only files (not directories) in the current directory: `for f in *; do [[ -f "$f" ]] && echo "$f"; done`
3. Write a function `require()` that checks if a command is installed. If not, print an error and exit 1. Test it with `require uv` and `require nonexistent`.
4. Given `VAR="2024-05-27"`, extract just the year using string stripping.
5. Write a while loop that counts from 10 down to 1 and prints "Liftoff!" after.

---

## Summary

| Concept | Syntax |
|---------|--------|
| Script header | `#!/usr/bin/env bash` + `set -euo pipefail` |
| Variable | `NAME="value"` |
| Use variable | `"$NAME"` or `"${NAME}"` |
| Argument | `"$1"` `"$@"` `$#` |
| Default value | `"${VAR:-default}"` |
| File test | `[[ -f file ]]` `[[ -d dir ]]` |
| String test | `[[ -z "$V" ]]` `[[ "$A" == "$B" ]]` |
| Number test | `[[ $A -gt $B ]]` |
| If statement | `if [[ ]]; then ... elif ... else ... fi` |
| For loop | `for x in list; do ... done` |
| While loop | `while [[ ]]; do ... done` |
| Function | `fn() { local x="$1"; ... }` |
| Exit code | `$?` `exit 0` `exit 1` |

[← Permissions](03-permissions-chmod.md) | [Next: Pipes & Text Processing →](05-pipes-text-processing.md)
