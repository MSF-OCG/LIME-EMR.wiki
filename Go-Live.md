## Go-live Technical Sequence

### Setup + deploy
1. Deploy latest LIME
2. Verify Backups
3. Verify URLS
4. Verify monitors

### DB prep
2. Use UAT DB - run clean patient script
3. Run create users script
4. Implementer to review 

### OpenFN
5. Run OpenFN WF1 on CH555 - use cursor to fetch smaller samples of data ( { "lastRunDateTime":"2025-04-03T010:01:24.000Z" }
6. QA OpenMRS on CH555 (check patients created + OpenMRS IDs in DHIS2)
7. Replicate on Prod
8. Run OpenFN WF2 on CH555
9. QA DHIS2 on CH555 (patient obs)
10. Replicate on Prod

###