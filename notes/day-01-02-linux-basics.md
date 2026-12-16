1. What Linux actually is
Why it matters: Most servers, cloud machines, routers, and security tools (Kali, Wireshark, Nmap) run on Linux. Attackers and defenders both live in its terminal.

Analogy: Think of a car.

The kernel is the engine. It talks to the hardware (CPU, memory, disk).
The distro (Ubuntu, Kali, Debian) is the full car: the engine plus the dashboard, seats, and tools around it.
The shell (like bash) is your steering wheel. It’s the program that takes your typed commands and passes them to the kernel.

2. Anatomy of a command
 command   -option   argument
  ls        -l        /home
Command: what to do (ls = list)
Option (flag): how to do it (-l = long detailed format)
Argument: what to do it on (/home = this folder)

3. The filesystem is a tree
Linux has no C: or D: drives. Everything starts from one root, /.
/
├── home/     ← user files (like "Users" in Windows)
│   └── tryhackme/
├── etc/      ← config files (passwords, settings)
├── var/      ← logs (very important for SOC work!)
├── tmp/      ← temporary files
└── root/     ← the admin user's home

4. The commands from Part 1, grouped by purpose
Purpose	Commands
Where am I / who am I	pwd, whoami
Look around	ls, cd, cat
Search	find (searches file names), grep (searches inside files)
Chain things	&&, >, >>

The shell operators are the tricky part. > overwrites a file and >> appends to it:
echo hello > a.txt      # a.txt now contains: hello
echo world >> a.txt     # a.txt now contains: hello, then world
echo oops > a.txt       # a.txt now contains only: oops (old content gone!)
