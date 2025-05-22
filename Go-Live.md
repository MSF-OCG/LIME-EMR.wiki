## Go-live Technical Sequence

### VM preparation
* Verify available space disk for LIME and BACKUPS  

### Setup + deploy  

* Deploy latest LIME  
* Verify Backups
* Verify URLs
* Verify monitors

### DB prep
* Use UAT DB - run clean patient script
* Run create users script
* Implementer to review 
```
zcat -v LIME-EMR-Tooling/Backups/Mosul/mosul__20250508_140058.sql.gz  | docker exec -i ozone-msf-mosul-mysql-1 /usr/bin/mysql -u root --password='dbpassword' openmrs -v
cat -v LIME-EMR-Tooling/Procedures/Reset\ Database/reset_db.sql | docker exec -i ozone-msf-mosul-mysql-1 /usr/bin/mysql -u openmrs --password='dbpassword' openmrs -v
cat -v LIME-EMR-Tooling/Users/Mosul_Users_202503172205.sql | docker exec -i ozone-msf-mosul-mysql-1 /usr/bin/mysql -u openmrs --password='dbpassword' openmrs -v
```

### OpenFN
* Run OpenFN WF1 on CH555 - use cursor to fetch smaller samples of data:
```
{
  "lastRunDateTime": "2024-09-07T12:00:00.000Z"
}
```
* QA OpenMRS on CH555 (check patients created + OpenMRS IDs in DHIS2)  
* Replicate on Prod (modify 
* Run OpenFN WF2 on CH555  
* QA DHIS2 on CH555 (patient obs)
* Replicate on Prod

### Security
* Ensure prod password for OpenFN and OpenMRS - not default
