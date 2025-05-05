# Requirements
* Nightly full backups at 2 am GMT
* Hourly incremental backups
* Backup folder: /home/backup/
* Backup log file: /var/log/backup.log
* Scheduler: Crontab
* Retention: 30 last full backups, 72 last hourly backups
* Redundancy: remote NAS managed by infra team
* Restoration granularity: hourly
* Solution: MariaDB Backup

# Setup
1. Add [.env](https://github.com/MSF-OCG/LIME-EMR-Tooling/blob/dev/Procedures/Backups/.env.example) with variables + backup scripts ([full](https://github.com/MSF-OCG/LIME-EMR-Tooling/blob/dev/Procedures/Backups/full_backup.sh), [incremental](https://github.com/MSF-OCG/LIME-EMR-Tooling/blob/dev/Procedures/Backups/incremental_backup.sh), [restore](https://github.com/MSF-OCG/LIME-EMR-Tooling/blob/dev/Procedures/restore/restore.sh)) on the VM
2. Configure variables in .env
3. Schedule scripts in crontab
```
# Full backup at 2:00 AM GMT daily
0 2 * * * /home/lime/full_backup.sh
# Incremental backup every hour on the hour
0 * * * * /home/lime/incremental_backup.sh
```
4. Add execute permission on scripts
```
chmod +x /home/lime/full_backup.sh /home/lime/incremental_backup.sh
```
5. Configure logs
```
/home/lime/full_backup.sh >> /var/log/backup.log 2>&1
/home/lime/incremental_backup.sh >> /var/log/backup.log 2>&1
/home/lime/restore_backup.sh >> /var/log/backup.log 2>&1
```
6. Verify scripts execution (nightly and hourly) + restoration
7. Verify monitoring metrics reporting correctly

# Manual execution examples
* Run full backup  
```
bash full_backup.sh
```
* Run incremental backup  
```
bash incremental_backup.sh
```
* Run restore backup
```
bash restore_backup.sh --full /home/backup/full/2025-05-01_16-45-10/ --incremental /home/backup/incremental/2025-05-01_16-45-24/
export TRAEFIK="false" && ./stop-demo.sh
export TRAEFIK="false" && ./start-demo.sh
```

# Restoration Demonstration on MSF FiWi CH555

https://github.com/user-attachments/assets/b387e32a-aabe-44cf-81ff-cb829097516d

# Contact Person
[Michael Bontyes (Madiro)](https://github.com/MSF-OCG/LIME-EMR-Tooling/commits?author=michaelbontyes)

