# Richard Onwumere


# Linux Backup Automation with systemd

This project is a simple, production-style backup automation solution for Linux servers.

## Features

- Backs up a configurable source directory to a backup directory
- Creates timestamped `.tar.gz` archives
- Logs each run to `backup.log`
- Runs on demand via `systemd` service
- Runs automatically on a schedule using a `systemd` timer (daily at 01:00)

## Files

- `lab-backup.sh` – main backup script
- `lab-backup.service` – systemd service unit
- `lab-backup.timer` – systemd timer unit

## Usage (Example)

```bash
# Copy files into place
cp lab-backup.sh /usr/local/bin/
chmod +x /usr/local/bin/lab-backup.sh
cp lab-backup.service /etc/systemd/system/
cp lab-backup.timer /etc/systemd/system/

systemctl daemon-reload
systemctl enable --now lab-backup.timer
systemctl start lab-backup.service

