# 0.1 Linux Basics

Every Kubernetes node is a Linux machine, and most debugging happens in a Linux shell.

## What to learn

### Shell navigation
`pwd`, `ls -la`, `cd`, `mkdir -p`, `cp`, `mv`, `rm -r`, `touch`, `cat`, `less`, `head`, `tail -f`, `find`, `which`, `man`, pipes (`|`), redirects (`>`, `>>`, `2>&1`), environment variables (`export`, `$PATH`).

### File permissions
- Read `ls -l` output: `-rwxr-xr--`.
- `chmod` (numeric `755` and symbolic `u+x`), `chown`, `umask`.
- Why containers should not run as root (links to Phase 7).

### Users and groups
`whoami`, `id`, `useradd`, `usermod -aG`, `/etc/passwd`, `/etc/group`, `sudo`, `su`.

### Processes
`ps aux`, `top`/`htop`, `kill`, `kill -9`, `pkill`, signals (`SIGTERM` vs `SIGKILL`), foreground/background (`&`, `jobs`, `fg`), `nohup`, exit codes (`echo $?`).
Kubernetes relies on `SIGTERM` for graceful shutdown.

### systemd services
`systemctl start|stop|restart|status|enable`, `journalctl -u <service> -f`, unit files in `/etc/systemd/system/`. `kubelet` and `containerd` run as systemd services.

### Package managers
`apt` (Debian/Ubuntu), `yum`/`dnf` (RHEL), install/remove/update/search.

### Text tools
- `grep` (`-i -r -n -v -E`), `sed` (substitute), `awk` (print columns), `cut`, `sort`, `uniq`, `wc`, `tr`, `xargs`.
- `jq` for JSON.

### Editors
`vim` (modes, `i`, `Esc`, `:wq`, `:q!`, `dd`, `yy`, `p`, `/search`) or `nano`. The CKA/CKAD exams need a terminal editor.

### Bash scripting
Variables, conditionals (`if`), loops (`for`, `while`), functions, arguments (`$1`, `$@`), `set -euo pipefail`.

### Disk and system info
`df -h`, `du -sh`, `free -m`, `uptime`, `uname -a`, `lsblk`, `mount`.

## Practice
1. Write `check_service.sh` that takes a service name, checks `systemctl is-active`, restarts it if down, and logs the result with a timestamp.
2. Find the 5 largest files under `/var/log` with `du` and `sort`.
3. Use `awk` to print the 1st and 3rd columns of `ps aux`.
4. Create a user, add them to a group, and make a file readable only by that group.

## Starter script
```bash
#!/usr/bin/env bash
set -euo pipefail
svc="${1:?usage: $0 <service>}"
if ! systemctl is-active --quiet "$svc"; then
  echo "$(date -Is) $svc is down, restarting" | tee -a /tmp/check_service.log
  sudo systemctl restart "$svc"
fi
```

## Checklist
- [ ] Can read and set permissions in both numeric and symbolic form
- [ ] Can find a process and stop it gracefully
- [ ] Can read service logs with `journalctl`
- [ ] Can chain `grep | awk | sort | uniq -c` to analyze a log
- [ ] Can edit a file in vim without help

## Resources
- *The Linux Command Line* (William Shotts, free online)
- https://linuxjourney.com
- https://overthewire.org/wargames/bandit (fun practice)
