## Guia para análise de Malware em sistemas GNU/Linux

Para cada fase da análise alguns comandos que poderão facilitar <code>ou não</code> o troubleshooting

### Análise dos processos em execução

```bash
top
htop
ps -f
ps --forest
ps -ef --forest
ps aux | grep [nome-do-processo]
```

### System Logs
```bash
journalctl -u sshd | grep "Failed password"
grep -E "failed|error|denied" /var/log/auth.log
grep -E "failed|error|denied" /var/log/syslog
```

## File System Investigation

### Find Suspicious Files
```bash
find / -type f -perm 777 2>/dev/null
find / -type f -mtime -1 2>/dev/null
find / -perm -4000 -o -perm -2000 2>/dev/null
ls -la /tmp /var/tmp /dev/shm
```

### File Integrity
```bash
sha256sum [filename]
md5sum [filename]
ldd $(which [suspicious_binary])
```

## User Account Audit

### Check Users
```bash
cat /etc/passwd
last | head -20
sudo lastb | head -10
ausearch -m USER_LOGIN
```

### Disable Accounts
```bash
sudo usermod -L [username]
sudo userdel -r [username]
```

## Network Analysis

### Active Connections
```bash
netstat -tunp | grep ESTAB
ss -tunap
ss -tulpn
route -n
```

### Traffic Monitoring
```bash
sudo tcpdump -i eth0 port 22 -n
sudo nethogs
```

## System Monitoring

### Memory and Performance
```bash
cat /proc/meminfo
sudo iotop -o
top -b -n1 | head -20
```

### Kernel Modules
```bash
lsmod
```

## Scheduled Tasks

### Cron Analysis
```bash
crontab -l
sudo crontab -l
ls -la /etc/cron*
grep cron /var/log/syslog
```

## Evidence Collection

### System Information
```bash
uname -a
uptime
df -h
```

### Backup Critical Logs
```bash
mkdir /tmp/forensics_$(date +%Y%m%d_%H%M%S)
cp /var/log/auth.log /tmp/forensics_*/
cp /var/log/syslog /tmp/forensics_*/
```

## Persistence Analysis

### Services and Startup
```bash
systemctl list-unit-files --state=enabled
systemctl list-units --type=service --state=running
ls -la /etc/init.d/
ls -la /etc/systemd/system/
ls -la ~/.bashrc ~/.profile /etc/profile
```

### Command History
```bash
history | tail -50
cat ~/.bash_history
```

## Rootkit Detection

### Install and Run Tools
```bash
sudo apt install rkhunter chkrootkit
sudo rkhunter --check --sk
sudo chkrootkit
```

## Remediation

### Kill Processes
```bash
kill -9 [PID]
pkill [process_name]
```

### Remove Files
```bash
rm -rf /path/to/malicious/file
rm -rf /home/username
```

## Audit Configuration

### File Monitoring
```bash
sudo auditctl -w /etc/passwd -p wa
ausearch -f /etc/passwd
ausearch -ts recent | aureport -x --summary
```

## SSH Hardening

### Edit `/etc/ssh/sshd_config`
```bash
PermitRootLogin no
Port 22000
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 60
```

### Apply Changes
```bash
sudo systemctl restart sshd
sudo sshd -t
```

## System Updates

### Package Management
```bash
sudo apt update && sudo apt upgrade
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
```

## Quick Security Check Script

```bash
#!/bin/bash
# quick_check.sh

echo "=== TOP CPU PROCESSES ==="
ps aux --sort=-%cpu | head -10

echo "=== NETWORK CONNECTIONS ==="
ss -tunap | grep ESTAB

echo "=== RECENT LOGINS ==="
last | head -5

echo "=== RECENT FILES IN /tmp ==="
find /tmp -type f -mtime -1 2>/dev/null

echo "=== WORLD WRITABLE FILES ==="
find /tmp /var/tmp -type f -perm 777 2>/dev/null | head -10
```

## Analysis Resources

- **VirusTotal**: https://www.virustotal.com/
- **AbuseIPDB**: https://www.abuseipdb.com/

## Critical Notes

- **Root compromise**: Consider full system rebuild
- **Document everything**: Keep detailed investigation logs
- **Change all passwords**: Implement strong password policy