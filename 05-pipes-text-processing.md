# Module 5 — Pipes & Text Processing

[← Bash Scripting](04-bash-scripting.md) | [Next: Production Scripts →](06-production-scripts.md)

> **Level:** Intermediate
> **Time:** 60–90 minutes

---

## How pipes work

The unix philosophy: small programs that do one thing well, connected together.

```mermaid
flowchart LR
    A["command1\nwrites stdout"] -->|"pipe |"| B["command2\nreads stdin"]
    B -->|"pipe |"| C["command3\nreads stdin"]
    C --> D["screen\nor file"]
```

Every command has three streams:

| Stream | Number | Default |
|--------|--------|---------|
| `stdin` | 0 | keyboard |
| `stdout` | 1 | screen |
| `stderr` | 2 | screen |

---

## Pipes

```bash
ls -la | grep ".sh"              # list files, then filter for .sh
cat file.txt | wc -l             # count lines in file
find . -name "*.py" | wc -l     # count python files
ps aux | grep python             # find python processes
history | grep chmod             # search command history
```

---

## Redirection

```bash
# stdout
command > file.txt          # write stdout to file (overwrites)
command >> file.txt         # append stdout to file
command > /dev/null         # discard stdout

# stderr
command 2> errors.txt       # write stderr to file
command 2>/dev/null         # discard errors

# both
command > out.txt 2>&1      # redirect stderr into stdout, both go to file
command &> out.txt          # shorthand for the above (bash 4+)
command > /dev/null 2>&1    # discard everything

# stdin
command < input.txt         # feed file to command's stdin

# tee — stdout to screen AND file simultaneously
command | tee output.txt
command | tee -a output.txt    # tee with append
```

**Process substitution — treat command output as a file:**
```bash
diff <(ls dir1) <(ls dir2)           # compare directory listings
comm <(sort file1) <(sort file2)     # compare sorted files
wc -l <(find . -name "*.py")        # count files found
```

---

## grep — searching text

```bash
grep "error" log.txt              # lines containing "error"
grep -i "error" log.txt           # case-insensitive
grep -n "error" log.txt           # show line numbers
grep -c "error" log.txt           # count matching lines
grep -l "TODO" *.py               # list filenames only (not lines)
grep -v "debug" log.txt           # invert — lines that do NOT match
grep -r "def hello" src/          # recursive search through directory
grep -E "error|warning" log.txt   # extended regex — match either
grep -w "error" log.txt           # whole word only (not "errors")
grep -A 2 "error" log.txt         # 2 lines After each match
grep -B 2 "error" log.txt         # 2 lines Before each match
grep -C 2 "error" log.txt         # 2 lines Context (before and after)
```

**Regex basics in grep:**
```bash
grep "^ERROR" log.txt        # lines starting with ERROR
grep "error$" log.txt        # lines ending with error
grep "err.r" log.txt         # . matches any single character
grep "err*" log.txt          # * means zero or more of the previous char
grep "[Ee]rror" log.txt      # character class — E or e
grep "[0-9]" log.txt         # any digit
```

**ripgrep — faster, smarter grep:**
```bash
# Install: brew install ripgrep
rg "def hello"                  # search all files recursively
rg "def hello" --type py        # only Python files
rg "TODO" -n                    # with line numbers
rg "error" -i                   # case insensitive
rg "pattern" src/               # in specific directory
rg "pattern" -l                 # filenames only
rg "pattern" --hidden           # include hidden files
```

> `rg` respects `.gitignore` automatically and is 10–100× faster than grep on large codebases.

---

## sed — stream editor

```bash
# Substitution: s/pattern/replacement/flags
sed 's/old/new/' file.txt           # replace first match on each line
sed 's/old/new/g' file.txt          # replace ALL matches (g = global)
sed 's/old/new/gi' file.txt         # case-insensitive global replace
sed 's/  */ /g' file.txt            # collapse multiple spaces to one

# Edit file in place
sed -i '' 's/old/new/g' file.txt    # Mac — needs empty string ''
sed -i 's/old/new/g' file.txt       # Linux

# Delete lines
sed '/^#/d' file.txt                # delete lines starting with #
sed '/^$/d' file.txt                # delete empty lines
sed '5d' file.txt                   # delete line 5

# Print specific lines
sed -n '5,10p' file.txt             # print lines 5 to 10
sed -n '/START/,/END/p' file.txt    # print between START and END markers

# Multiple operations
sed -e 's/foo/bar/g' -e 's/baz/qux/g' file.txt
```

**Mac vs Linux — the critical difference:**
```bash
# Mac requires an argument after -i (use '' for no backup)
sed -i '' 's/localhost/0.0.0.0/g' config.txt   # Mac
sed -i 's/localhost/0.0.0.0/g' config.txt       # Linux

# Portable (works on both):
if [[ "$OSTYPE" == "darwin"* ]]; then
  sed -i '' 's/old/new/g' file.txt
else
  sed -i 's/old/new/g' file.txt
fi
```

---

## awk — field processing

awk reads each line of input and splits it into fields (`$1`, `$2`, etc.) on whitespace.

```bash
# Print specific fields
awk '{print $1}' file.txt           # print first field
awk '{print $NF}' file.txt          # print last field ($NF = number of fields)
awk '{print $1, $3}' file.txt       # print fields 1 and 3
awk '{print NR, $0}' file.txt       # print line number then whole line

# Custom delimiter
awk -F: '{print $1}' /etc/passwd    # colon-delimited — print first field
awk -F, '{print $2}' data.csv       # CSV — print second column

# Conditions
awk '$3 > 100 {print $1}' data.txt  # print col 1 where col 3 > 100
awk 'NR==5' file.txt                # print only line 5
awk 'NR>=5 && NR<=10' file.txt      # print lines 5-10
awk '/pattern/' file.txt            # print lines matching pattern

# Math
awk '{sum += $1} END {print sum}' nums.txt     # sum a column
awk '{sum += $1} END {print sum/NR}' nums.txt  # average
awk 'BEGIN{OFS=","} {print $1,$2}' file.txt    # output with comma separator
```

**Practical one-liners:**
```bash
# Print all unique values in column 2
awk '{print $2}' file.txt | sort | uniq

# Find lines where field 1 matches a pattern
awk '$1 ~ /^ERROR/' log.txt

# Sum file sizes from ls -la
ls -la | awk '{sum += $5} END {print sum " bytes"}'
```

---

## sort, uniq, cut, tr, xargs

### sort

```bash
sort file.txt                   # alphabetical
sort -n file.txt                # numeric sort (treats numbers as numbers)
sort -r file.txt                # reverse order
sort -u file.txt                # sort and remove duplicates
sort -k2 file.txt               # sort by second column
sort -k2 -n file.txt            # sort by second column numerically
sort -t: -k3 -n /etc/passwd     # colon-delimited, sort by third column
```

### uniq

```bash
# Input must be sorted (uniq only removes ADJACENT duplicates)
sort file.txt | uniq            # remove duplicates
sort file.txt | uniq -c         # count occurrences
sort file.txt | uniq -d         # show only lines that are duplicated
sort file.txt | uniq -u         # show only lines that appear once

# Find most common words in a file:
tr ' ' '\n' < file.txt | sort | uniq -c | sort -rn | head -10
```

### cut

```bash
cut -d: -f1 /etc/passwd         # field 1, colon delimiter → usernames
cut -d: -f1,3 /etc/passwd       # fields 1 and 3
cut -d, -f2 data.csv            # second column of CSV
cut -c1-10 file.txt             # first 10 characters of each line
cut -c5- file.txt               # from character 5 to end of line
```

### tr — translate characters

```bash
echo "Hello World" | tr 'a-z' 'A-Z'    # uppercase
echo "Hello World" | tr 'A-Z' 'a-z'    # lowercase
echo "hello:world" | tr ':' '\n'        # replace colon with newline
echo "hello   world" | tr -s ' '       # squeeze multiple spaces into one
echo "hello" | tr -d 'aeiou'           # delete all vowels
echo "hello world" | tr -d ' '         # remove all spaces
```

### xargs

```bash
find . -name "*.pyc" | xargs rm              # delete all .pyc files
find . -name "*.py" | xargs wc -l           # count lines in all py files
echo "a b c" | xargs -n1 echo             # one item per line
find . -name "*.py" | xargs -P4 python3 -c "import sys; print(sys.argv[1])"  # parallel

# -I{} — use {} as placeholder
find . -name "*.py" | xargs -I{} cp {} {}.bak   # copy each with .bak suffix
ls *.txt | xargs -I{} mv {} done/{}              # move all .txt to done/
```

---

## Here-docs

A here-doc writes a multi-line string directly in a script. You've seen them constantly in `scaffold_claude.sh`.

### Basic form — write to a file

```bash
cat > config.toml << EOF
name = "myproject"
version = "0.1.0"
EOF
```

`EOF` is just a convention. You can use any word: `DONE`, `PYPROJECT`, `MD`. The closing word must be alone on its line, no spaces.

### Quoting the delimiter — the most important rule

```bash
PROJECT="myapp"

# Unquoted — variables expand inside
cat > readme.md << EOF
# $PROJECT
Created on $(date)
EOF
# File contains: "# myapp" and today's date

# Quoted — nothing expands inside (use this for code and config)
cat > script.py << 'EOF'
import os
path = os.environ["HOME"]   # $HOME is literal — bash does NOT expand it
EOF
```

> **Rule:** Writing code, TOML, JSON, or any text that contains `$`, `\`, or backticks? Use `<< 'EOF'`. Writing a template where you want `$PROJECT` to expand? Use `<< EOF`.

### Quoting reference

| Syntax | Variables expand? | Tab stripping? | Use for |
|--------|-------------------|---------------|---------|
| `<< EOF` | yes | no | templates with variables |
| `<< 'EOF'` | no | no | code, config, JSON |
| `<<- EOF` | yes | tabs only | indented template |
| `<<- 'EOF'` | no | tabs only | indented code/config |

### Indented here-docs with `<<-`

`<<-` strips leading **tab** characters (not spaces):

```bash
create_config() {
	cat > config.toml <<- 'EOF'
		name = "myproject"
		version = "0.1.0"
	EOF
	# file contains:  name = "myproject" (no leading tabs)
}
```

> In practice, most scripts just put the `EOF` at column zero to avoid tab confusion. `scaffold_claude.sh` does this.

### Other here-doc patterns

```bash
# Pass input to a command (not a file)
python3 << 'EOF'
x = 1 + 1
print(x)
EOF
# outputs: 2

# Append to a file
cat >> existing.md << 'EOF'
## New section added by script
EOF

# Write with sudo
sudo tee /etc/myapp.conf << 'EOF'
setting = "value"
EOF

# Store in a variable
CONTENT=$(cat << 'EOF'
line one
line two
EOF
)
echo "$CONTENT"
```

### Common mistakes

```bash
# WRONG: spaces before closing EOF
cat << EOF
hello
  EOF       # bash doesn't see this as the end — script hangs waiting

# WRONG: forgetting to quote when writing Python
cat > app.py << EOF
DATABASE_URL = os.environ["DATABASE_URL"]   # bash tries to expand $DATABASE_URL
EOF

# RIGHT: quote the delimiter for code
cat > app.py << 'EOF'
DATABASE_URL = os.environ["DATABASE_URL"]   # safe — literal
EOF

# WRONG: using spaces instead of tabs with <<-
# (tabs required, spaces not stripped)
```

---

## Exercises

1. Count how many `.py` files are in your project: `find . -name "*.py" | wc -l`
2. Find all `TODO` comments in `.py` files with filenames and line numbers: `grep -rn "TODO" --include="*.py"`
3. Replace all `localhost` with `0.0.0.0` in a config file without opening it (use the correct `sed` for your OS).
4. Show the 5 most common words in a text file: `tr ' ' '\n' < file.txt | sort | uniq -c | sort -rn | head -5`
5. Write a here-doc that creates `hello.sh` containing `echo "Hello $USER"` — verify `$USER` is literal (not expanded). Then write another version where it IS expanded.

---

## Summary

| Tool | Use for |
|------|---------|
| `\|` pipe | send stdout of one command to stdin of next |
| `>` | write stdout to file (overwrite) |
| `>>` | write stdout to file (append) |
| `2>/dev/null` | discard errors |
| `2>&1` | merge stderr into stdout |
| `tee` | write to file AND show on screen |
| `grep` | search for lines matching a pattern |
| `rg` | faster grep, respects .gitignore |
| `sed` | find and replace in a stream |
| `awk` | field processing, column math |
| `sort` | sort lines |
| `uniq` | remove/count duplicates (sort first) |
| `cut` | extract specific columns |
| `tr` | translate/delete characters |
| `xargs` | build commands from stdin |
| `<< 'EOF'` | write multi-line string to file or command |

[← Bash Scripting](04-bash-scripting.md) | [Next: Production Scripts →](06-production-scripts.md)
