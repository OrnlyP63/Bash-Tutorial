# Module 3 — Permissions & chmod

[← File Management](02-file-management.md) | [Next: Bash Scripting →](04-bash-scripting.md)

> **Level:** Beginner to Intermediate
> **Time:** 20–30 minutes

---

## How permissions work

Every file and directory on Mac/Linux has three permission groups and three permission types.

```
-  rwx  r-x  r--   1  you  staff  2048  May 27  script.sh
│  │    │    │
│  │    │    └── other  (everyone else on the system)
│  │    └─────── group  (users in the same group)
│  └──────────── owner  (you — the file creator)
└─────────────── file type: - = file, d = directory, l = symlink
```

**Three permission types:**

| Letter | Name | On a file | On a directory |
|--------|------|-----------|----------------|
| `r` | read | view contents | list contents with `ls` |
| `w` | write | modify/delete | create/delete files inside |
| `x` | execute | run as a program | enter with `cd` |

---

## Reading permissions with ls -la

```bash
ls -la
```

```
drwxr-xr-x   you  staff  projects/
-rw-r--r--   you  staff  readme.md
-rwxr-xr-x   you  staff  script.sh
lrwxr-xr-x   you  staff  link -> /real/path
│││ │││ │││
│││ │││ └┴┴── other: r--
│││ └┴┴───── group: r-x
│└┴┴──────── owner: rwx
└─────────── file type
```

---

## Numeric chmod

Each permission is a number. Add them for each group:

| Number | Binary | Permissions |
|--------|--------|-------------|
| `7` | 111 | rwx — read, write, execute |
| `6` | 110 | rw- — read, write |
| `5` | 101 | r-x — read, execute |
| `4` | 100 | r-- — read only |
| `0` | 000 | --- — nothing |

```bash
chmod 755 script.sh    # rwxr-xr-x  owner=7 group=5 other=5
chmod 644 file.txt     # rw-r--r--  owner=6 group=4 other=4
chmod 600 secret.key   # rw-------  owner=6 group=0 other=0
chmod 700 privatedir/  # rwx------  owner=7 group=0 other=0
chmod 777 shared/      # rwxrwxrwx  everyone can do everything (avoid)
```

**The two you'll use 95% of the time:**

```bash
chmod 755 script.sh    # scripts and directories — everyone can read/run, only you can write
chmod 644 file.txt     # regular files — everyone can read, only you can write
```

---

## Symbolic chmod

Instead of numbers, use letters:

| Symbol | Meaning |
|--------|---------|
| `u` | user/owner |
| `g` | group |
| `o` | other |
| `a` | all (u+g+o) |
| `+` | add permission |
| `-` | remove permission |
| `=` | set exactly |

```bash
chmod +x script.sh        # add execute for everyone
chmod -x script.sh        # remove execute for everyone
chmod u+x script.sh       # add execute for owner only
chmod go-w file.txt       # remove write from group and other
chmod a+r file.txt        # add read for all
chmod u=rw,go=r file.txt  # set exactly: owner rw, group and other r
```

---

## chmod decision flowchart

```mermaid
flowchart TD
    A["You created a file"] --> B{"What is it?"}
    B -->|"Shell script .sh"| C["chmod +x\nor chmod 755"]
    B -->|"Config or data file"| D["chmod 644\ndefault is fine"]
    B -->|"Private key or secret"| E["chmod 600\nowner only"]
    B -->|"Directory"| F{"Who needs access?"}
    F -->|"Just you"| G["chmod 700"]
    F -->|"Others need to read"| H["chmod 755"]
    C --> I["Everyone can run it\nonly you can edit it"]
    D --> J["Everyone can read\nonly you can write"]
    E --> K["Only you can read or write\nSSH keys MUST be 600"]
```

---

## chown — change owner

```bash
chown you file.txt              # change owner to you
chown you:staff file.txt        # change owner AND group
chown -R you mydir/             # change recursively (all files inside)
sudo chown root /etc/myconfig   # system files need sudo
```

```bash
# See current owner
ls -la file.txt
# -rw-r--r--  1  you  staff  ...
#                 ^^^  ^^^^^
#                 owner group
```

---

## sudo — run as root

Some files are owned by root and can only be modified with elevated privileges.

```bash
sudo chmod 644 /etc/hosts      # modify a system file
sudo chown root:wheel /etc/hosts
sudo mkdir /usr/local/myapp    # create in a system directory
```

> **On Mac:** your user is usually already an admin. `sudo` just asks for your password.
> **On Linux servers:** you may need to be added to the `sudo` or `wheel` group by an admin first.

```bash
sudo -l                        # see what sudo commands you're allowed to run
sudo !!                        # re-run the last command with sudo
```

---

## Common permission patterns

| Situation | Command |
|-----------|---------|
| Make a script runnable | `chmod +x script.sh` |
| Scripts in a project | `chmod 755 *.sh` |
| Config files | `chmod 644 config.toml` |
| SSH private key | `chmod 600 ~/.ssh/id_ed25519` |
| SSH public key | `chmod 644 ~/.ssh/id_ed25519.pub` |
| SSH directory | `chmod 700 ~/.ssh` |
| Web server files | `chmod 644 *.html` |
| Web server directories | `chmod 755 public/` |

> **SSH keys are strict:** if `~/.ssh/id_ed25519` is not `600`, SSH refuses to use it.

---

## Mac vs Linux differences

| Thing | Mac | Linux |
|-------|-----|-------|
| Default umask | `022` | `022` |
| Root account | Disabled by default | Enabled |
| sudo timeout | 5 minutes | 5 minutes |
| `chown` syntax | same | same |
| System files | `/etc`, `/usr` | `/etc`, `/usr` |
| `ls -l` output | slightly different format | slightly different format |

---

## Exercises

1. Create `~/practice/hello.sh` with `echo "hello"` inside. Try running it — permission denied. Add execute: `chmod +x hello.sh`. Run it again.
2. Create `~/practice/secret.txt` with a password inside. Set `chmod 600 secret.txt`. Run `ls -la` and read the permission string.
3. Create a directory `~/practice/shared/`. Set `chmod 755`. Check permissions with `ls -la ~/practice/`.
4. Run `ls -la ~/.ssh/` (if it exists). Verify `id_ed25519` is `600` and `id_ed25519.pub` is `644`.
5. Decode these permission strings without looking them up:
   - `drwxr-xr-x` → what number? who can do what?
   - `-rw-r--r--` → what number? who can do what?
   - `-rwx------` → what number? who can do what?

---

## Summary

| Command | Description |
|---------|-------------|
| `chmod 755 file` | rwxr-xr-x — scripts, directories |
| `chmod 644 file` | rw-r--r-- — regular files |
| `chmod 600 file` | rw------- — secrets, SSH keys |
| `chmod +x file` | add execute for everyone |
| `chmod -w file` | remove write for everyone |
| `chown user file` | change owner |
| `chown user:group file` | change owner and group |
| `sudo cmd` | run command as root |
| `ls -la` | show permissions |

[← File Management](02-file-management.md) | [Next: Bash Scripting →](04-bash-scripting.md)
