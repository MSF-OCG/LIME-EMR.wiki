## Go-live Technical Sequence

### Setup + deploy
1. Deploy latest LIME
2. Verify Backups
3. Verify URLS
4. Verify monitors

### DB prep
1. Use UAT DB - run clean patient script
2. Run create users script
3. Implementer to review 

### OpenFN
a1. Run OpenFN WF1 on CH555 - use cursor to fetch smaller samples of data ( { "lastRunDateTime":"2025-04-03T010:01:24.000Z" }  
a2. QA OpenMRS on CH555 (check patients created + OpenMRS IDs in DHIS2)  
a3. Replicate on Prod  
b1. Run OpenFN WF2 on CH555  
b2. QA DHIS2 on CH555 (patient obs)
b3. Replicate on Prod