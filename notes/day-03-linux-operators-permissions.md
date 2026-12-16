# Day 3: Paths, operators, permissions, sudo and file management

**Date:** 13 Dec 2026
**Environment:** Kali Linux in VirtualBox (my own VM)

## What I learned

### 1. Paths
- **Absolute path** starts with `/` and works from anywhere: `/etc/passwd`
- **Relative path** starts from where I am: `practice/test.tst`

| Symbol | Meaning | Example |
|---|---|---|
| `~` | my home folder | `cd ~` → `/home/kali` |
| `.` | the folder I'm in | |
| `..` | one folder up | `cd ..` from `/home/kali` → `/home` |

- Two `cd ..` from `/home/kali` lands on `/`, the top of the filesystem. At `/`, `cd ..` stays at `/`.
- "Root" means three different things:
  - `/` is the top of the filesystem tree
  - `root` is the admin user
  - `/root` is the admin's home folder

### 2. Shell operators: `&&` and `&`
- `&&` runs the second command **only if the first succeeded**.
  ```
  mkdir demo && echo "done"     # prints done
  mkdir demo && echo "done"     # second time: mkdir fails (exists), nothing printed
  ls /root && echo "done"       # Permission denied, nothing printed
  ```
- `&` runs a command in the **background** and gives the prompt back immediately.
  ```
  sleep 10 &
  ```

### 3. Flags
Flags change how a command behaves.

| Command | Output |
|---|---|
| `ls` | plain list |
| `ls -l` | long format: permissions, owner, group, size, date |
| `ls -a` | includes hidden files (names starting with `.`) |
| `ls -la` | both together |

### 4. Permissions
`-rw-r-----` is read as: **type, owner, group, others**.

| Part | Who | Can do |
|---|---|---|
| `-` | type | file (`d` = directory) |
| `rw-` | owner | read, write |
| `r--` | group | read only |
| `---` | others | blocked (Permission denied) |

`r` = read, `w` = write, `x` = execute, `-` = not allowed.

### 5. `sudo` and `/etc/shadow`
- `/etc/shadow` is a **file** (not a folder) that stores password **hashes**, not plain-text passwords.
- It is owned by root and locked so normal users can't read it.
- `sudo` borrows root's power for **one command**, then I'm a normal user again.
  ```
  cat /etc/shadow          # Permission denied
  sudo cat /etc/shadow     # works after entering my password
  ```
- Reading it required `sudo` because without root access anyone could try to crack the hashes.

### 6. File management
| Command | What it does |
|---|---|
| `touch a.txt` | create an empty file |
| `cp a.txt b.txt` | copy (source first, then the copy). Original stays. |
| `mv b.txt c.txt` | rename. `b.txt` no longer exists. |
| `mv c.txt lab` | move into the folder `lab` |

`cp` = photocopy (more files). `mv` = pick up and put down (same number of files).

## Lab done
- `cat /etc/shadow` → Permission denied
- `sudo cat /etc/shadow` → printed one line per user (username, hash field, dates)
- Ran `ls -l`, `ls -a`, `ls -la`
- Practised `touch` and `cp` in `~/practice`

## Mistakes and fixes
- Thought `&&` runs the next command even when the first one fails. Fix: it checks **success or failure**.
- Called `/etc/shadow` a "folder". Fix: it's a file inside `/etc`.


> Note: no real hashes or passwords are included in this file on purpose.
