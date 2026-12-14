# Debian-default

## The Restic Backup Script
Download the script with:
```bash
d=$(mktemp -d) && curl -fsSL https://raw.githubusercontent.com/The12Forest/Debian-default-installer/refs/heads/main/BackupScriptRestic.sh -o "$d/restic-backup.sh" && sudo bash "$d/restic-backup.sh" -i
```
