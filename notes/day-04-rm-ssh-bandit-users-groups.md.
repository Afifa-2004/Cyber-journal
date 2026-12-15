# Day 4: rm, SSH, OverTheWire basics, directories, users and groups

**Date:** 15 Dec 2026
**Environment:** Kali Linux in VirtualBox (my own VM) and the OverTheWire Bandit wargame

## What I learned

### 1. `rm` (delete)
| Command | What it does |
|---|---|
| `rm a.txt` | delete a file, **no undo** |
| `rm -i a.txt` | ask yes/no before deleting |
| `rm -r lab` | delete a folder and everything inside |

Habit: run `pwd` and `ls` first, then `rm`. Practise only inside `~/practice`.

### 2. SSH (Secure Shell)
- Logs me into another computer over an **encrypted** connection.
- Pattern: `ssh username@address`, then `exit` to leave.
- After connecting, commands run on the **remote** machine. The prompt shows which machine I'm on.
- Safe practice: my Kali connects to itself.
  ```
  sudo systemctl start ssh
  ssh kali@localhost
  exit
  sudo systemctl stop ssh
  ```
- Stop services I'm not using. A running service is an open door (attack surface).
- The first-connection question ("yes/no") asks whether I trust this machine. A changed fingerprint on a real network is a warning sign.

### 3. OverTheWire Bandit (free SSH practice game)
- Connects with a custom port: `-p` chooses the port (the numbered door).
- The password found in one level is for the **next** user.
- Concepts I practised in levels 0 to 3:
  - `ls` and `cat` to find and read a file
  - a file name starting with `-` looks like a flag, so `./` in front makes it a path
  - spaces split words, so keep a name together with quotes or **Tab completion**
  - hidden files start with `.`, so `ls -a` shows them
  - `Ctrl+C` stops a stuck command
  - Kali terminal copy/paste: `Ctrl+Shift+C` and `Ctrl+Shift+V`
- Game passwords stay in a private note and are not published here.

### 4. Common directories
| Folder | What lives there |
|---|---|
| `/bin` | basic programs like `ls`, `cat` |
| `/tmp` | temporary files, anyone can write (attackers like it) |
| `/dev` | devices shown as files, e.g. `/dev/null` |
| `/opt` | extra software |
| `/var/log` | logs (evidence) |
| `/etc` | config files |

### 5. Users and groups
- A **user** is an account. A **group** is a set of users who share access.
- Every user has a **UID**. Root is UID `0`.
- `id` shows my UID and groups. `groups` shows just groups.
- `/etc/passwd` lists users and has **no passwords**. The `x` means the hash is in `/etc/shadow`.
- In `-rw-r----- 1 root shadow`, the first name (`root`) is the **owner** and the second (`shadow`) is the **group**.

## Lab done
- Deleted a test file with `rm -i` and confirmed it was gone with `ls`
- SSH from Kali to itself, then logged into the Bandit server on port 2220
- Completed Bandit levels 0 to 3
- Ran `ls`, `ls /bin`, `cat /etc/passwd` and `id`

## Mistakes and fixes
- Used `cat` on a folder ("Is a directory"). Fix: `cd` for folders, `cat` for files.
- Used `cp` with only one argument. Fix: `cp source destination`.
- Typed `cat . / -` with spaces. Fix: a path is one word.
- Logged in as the wrong Bandit user. Fix: the new password is for the next user.
- Wrote `temp` instead of `/tmp`. Fix: Linux needs exact names.
- Mixed up owner and group. Fix: first name is owner, second is group.

## Next step
- Networking basics: IP addresses, ports, DNS
- Bandit level 4 onwards
