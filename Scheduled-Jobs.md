There are some regularly scheduled jobs run for GetIt.

## GetIt Jobs
GetIt runs a few scheduled jobs, through jenkins.

### Aleph Refresh
Refreshes the in memory Aleph configuration from the latest tables.
Happens @midnight every night.

### Nightly Maintenance
This is an [Umlaut thing](/team-umlaut/umlaut/wiki/Production-Deployment#nightly-maintenance).
Happens after the Aleph refresh completes.

### NYU Solr Reindex
Reindex NYU's Solr search tool.
Happens @midnight every Saturday night.

### The New School Solr Reindex
Reindex the New School's Solr search tool.
Happens @midnight every Saturday night.

### Cooper Union  Solr Reindex
Reindex Cooper Union's Solr search tool.
Happens @midnight every Saturday night.

## SFX Jobs

Since GetIt it tightly coupled with SFX, we've listed a few
relevant scheduled jobs that SFX runs, via cron, and their times.

### KB Update
The SFX Knowledge Base is updated at 6 AM on the 7, 14, 21 and 28 of every month.

### NYU SFX A-Z Index Rebuild
The NYU SFX A-Z journal title index is rebuilt everyday at 4 AM.

### Cooper Union SFX A-Z Index Rebuild
The Cooper Union SFX A-Z journal title index is rebuilt everyday at 5:45 AM.

