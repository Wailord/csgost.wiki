**In-Progress**
- Have win % for selected teams displayed
  - Maybe win% as T, win% as CT as well?
    - General stats are there, not T/CT specific yet

**To-Do**
- Implement server-side pagination so things are fast again (https://github.com/begriffs/angular-paginate-anything)
- Sorting doesn't always work correctly, boo
- Add team collection
  - Teams should have:
    - Names
    - HLTV urls
    - Last active roster
- Add player collection
  - Players should have:
    - Names
    - HLTV id
    - Rank
- Build team ranker (player ranker) and assign points
- Add a bet_matches collection
  - A bet_match should have:
    - HLTV id
    - team1 id
    - team2 id
    - date
    - $ on team 1
    - $ on team 2
- Add checkboxes for players that must have played for a team (ie only select nV games in which kennyS played)

**Completed**
- Bold winners of matches
- Fix team sorting (treat uppercase and lowercase the same)
- Add TSM (oops)
- Add Favicons; maybe logo somewhere?
- Add status text (ie 34 records found, no records found)
- Paginate
- Parse HLTV natively instead of relying on a python and cron process
  - This needs refactored to rely on simply check matchID pages and ignoring the HLTV match listings altogether
- Adjust matches database
  - Reinsert all records and let Mongo handle the id system itself
  - Have HLTV id as a separate field
- Add a separate API call for abbreviated information (date, event, teams, score) so we don't have to give way more info than is wanted
- Strikethrough teams that lost (in addition to red coloring)
- Switch over the parser to use the recent matches list instead of the stats page; if we can take player stats from a game, do so, otherwise do not
- Refactor this terrible layout hltvparser (this will always need done)
- Add team icons (this is done, but will be an ongoing thing)
  - This should be based on the HLTV team id, and the images will be hand-saved and resized locally