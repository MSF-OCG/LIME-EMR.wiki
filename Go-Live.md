## Go-live Technical Sequence

### A) Setup + deploy
Verify available space disk for LIME and BACKUPS 
Deploy latest LIME
2. Verify Backups
3. Verify URLS
4. Verify monitors

### B) DB prep
1. Use UAT DB - run clean patient script
2. Run create users script
3. Implementer to review 

### C) OpenFN
1. Run OpenFN WF1 on CH555 - use cursor to fetch smaller samples of data:
```
{
  "lastRunDateTime": "2024-09-07T12:00:00.000Z"
}
```
2. QA OpenMRS on CH555 (check patients created + OpenMRS IDs in DHIS2)  
3. Replicate on Prod (modify 
4. Run OpenFN WF2 on CH555  
5. QA DHIS2 on CH555 (patient obs)
6. Replicate on Prod