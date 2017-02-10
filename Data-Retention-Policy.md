## Users

Users who haven't logged in for **over a year** are deleted from the GetIt database every year on September 1st.

This doesn't affect any user's access and only serves the purpose of keeping the database to a reasonable and current size.

If a user hasn't accessed Libraries for over a year but is still an active member of the community, they will be recreated in the database when they next login.

[![Build Status](http://jenkins.library.nyu.edu/buildStatus/icon?job=GetIt Cleanup Users Cron)](http://jenkins.library.nyu.edu:8080/view/GetIt/job/GetIt%20Cleanup%20Users%20Cron/)

## Permalinks

Permalinks are never deleted.

However, it should be noted that there is a `last_access` field on the Permalink model that could be used as a marker to delete little used ones. The database (as of 02/2017) is approaching 10 million records so we may want to discuss this policy again in the near future.
