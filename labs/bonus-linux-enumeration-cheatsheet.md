# Bonus · Linux Enumeration Cheat Sheet

**Category:** Post-Exploitation / General Reference
**Context:** A checklist of first commands to run on a Linux box in CTFs and labs.

## Checklist & Commands

### 1. Find where you are and list the files
```bash
pwd
ls -la
```
`pwd` prints the current working directory; `ls -la` lists all files (including hidden dotfiles) with permissions, owner, size, and timestamps.

### 2. Read a file with `cat`
```bash
cat filename.txt
cat -n file        # with line numbers
less file           # paginated view for long files
head -n 20 file     # first 20 lines
tail -n 20 file     # last 20 lines
```

### 3. Check who you are and your groups
```bash
whoami
id
groups
```
`whoami` gives the current username. `id` gives UID, GID, and all group memberships in one shot. `groups` lists just the group names.

### 4. Search the filesystem with `find`
```bash
find / -name "filename" 2>/dev/null
find / -type f -perm -4000 2>/dev/null    # SUID binaries
find / -newer /tmp/somefile 2>/dev/null   # files modified after a reference file
find / -type f -perm -o+w 2>/dev/null     # world-writable files
```
`2>/dev/null` suppresses "permission denied" noise from unreadable directories. `-type f`/`-type d` restrict to files/directories; `-perm` filters by permission bits.

### 5. Search inside files with `grep`
```bash
grep "pattern" filename
grep -r "pattern" /path/to/dir 2>/dev/null   # recursive
grep -rn "password" /etc 2>/dev/null         # recursive + line numbers
grep -i "pattern" file                       # case-insensitive
```

### 6. Inspect a file with unsafe permissions
```bash
ls -l filename
stat filename
```
`ls -l` shows the permission string (e.g. `-rwxrwxrwx`) and owner/group. `stat` gives more detail including octal mode and access/modify/change timestamps.

### 7. List running processes
```bash
ps aux
ps -ef
top       # or htop, for a live view
```
`ps aux` shows every process with user, PID, CPU/mem usage, and full command line, useful for spotting unexpected daemons or processes running with unusual privileges.

### 8. List listening network ports
```bash
ss -tulnp
netstat -tulnp   # older tool, may need net-tools installed
```
`-t` = TCP, `-u` = UDP, `-l` = listening only, `-n` = numeric (skip DNS lookups), `-p` = show the owning process (usually needs root for full visibility). If neither tool is installed, listening sockets can be read manually from `/proc/net/tcp` (hex-encoded local address/port, little-endian; state `0A` = `TCP_LISTEN`).

## Related finding: unsafe cron script permissions

While running this checklist during Lab 13 (Linux Privilege Escalation), `find` and `ls -l` surfaced `/opt/backup.sh`, root-owned but world-writable (`-rwxrwxrwx`, `777`) and executed by a root cron job every 5 minutes:

```bash
ls -l /opt/backup.sh
# -rwxrwxrwx 1 root root ... /opt/backup.sh
```

This is a textbook privilege-escalation vector: root-owned + world-writable + executed by a privileged scheduled process = any unprivileged local user can edit the script to run arbitrary commands as root on the next cron tick (e.g. adding themselves to `sudo`, spawning a reverse shell). See `13-linux-privilege-escalation.md` for the full exploitation chain.

**Fix:** cron scripts and any file executed by a privileged process should be root-owned *and* restrictively permissioned (`chmod 750` or stricter), never world-writable.

## Takeaways
- These eight steps are a good first pass on any Linux box in a CTF or a lab.
- The permission-inspection step (`ls -l`, `stat`, and the world-writable `find` sweep) is consistently the highest-value step for spotting privilege-escalation vectors, as demonstrated directly by the `backup.sh` finding above.
- Suppressing noise (`2>/dev/null`) matters in practice. Unfiltered `find /` output against a full filesystem is often unusable without it.
