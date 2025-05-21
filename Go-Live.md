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
