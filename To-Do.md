**In-Progress**
- Parse HLTV natively instead of relying on a python and cron process
  - This needs refactored to rely on simply check matchID pages and ignoring the HLTV match listings altogether
  - Everything is being parsed successfully now (the old way, see above); just gotta push it up to a db

**To-Do**
- Add team icons
  - This should be based on the HLTV team id, and the images will be hand-saved and resized locally
- Add team database
  - Teams should have:
    - Names
    - HLTV urls
    - Last active roster
- Adjust matches database
  - Reinsert all records and let Mongo handle the id system itself
  - Have HLTV id as a separate field
- Add player database
  - Players should have:
    - Names
    - HLTV id
    - Rank
- Build team ranker (player ranker) and assign points

**Completed:**
- Bold winners of matches
- Fix team sorting (treat uppercase and lowercase the same)
- Add TSM (oops)
- Add Favicons; maybe logo somewhere?
- Add status text (ie 34 records found, no records found)
- Paginate