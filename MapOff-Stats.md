
# Goal

Friday March 27 is the [Map Off](http://mapgive.state.gov/events/mapoff/). We want real time visualization of mapping stats. This work can inform a more stable platform for event and project stats in the future.

Demo at http://ec2-54-242-150-21.compute-1.amazonaws.com/osm-history/chart.html

# Data

The OSMTM automatically sets changeset comments for editors. There is a unique one for each project (need a list of these). There should also be #MapOff in each one.

Over the day of the MapOff (and maybe a few days before), data will be collected, processed, visualized.

## Changesets

Changesets are collected in "realtime" by [osm-meta-util](https://github.com/mikelmaron/osm-meta-util). osm-meta-util is a node script to read changeset replication files, and convert to JSON. After a bug fix a couple days ago, I ran it for lengthy periods without any issues.

I've forked this to filter changesets to a list of tags, passed on command line; and to update a mongodb.

The mongodb conforms to what is used by [osm-history](https://github.com/mikelmaron/osm-history). osm-history is a Ruby project for analysing OSM data loaded into mongodb; and generating and visualizing the results in JSON.

My fork of osm-history has an additional rake task to execute osm-meta-util, with changeset_tags specified in the configuration.

   rake import:realtime mapoff-awconfig.yml

_This is now running on the server. There is no monitoring of the process. And it is adding changesets it should not ... why? Extra space._

_Also, need to make sure collection structure matches what's in osm-history. Especially indexing_
## Features

Currently, only changesets are created by osm-meta-util; need to get the features also. There are at least two ways to approach this. First would be another rake task, called periodically by cron, which would hit the API to collect features in each changeset, then mark each changeset as done in the changeset collection. Another would be a script (node or ruby) which would periodically hit the replication files, and load any features belonging to any changesets in the database. 

Now implemented in osm-history is the first approach. It collects nodes and ways listed in a changeset, and retrieves all referenced nodes. It does not handle relations, nor does it handle deletes.

    rake import:nodeways mapoff-awconfig.yml

# Questions

These are the questions we'd ideally like to answer. These are run within osm-history as a Rake task. Probably would set it up in cron to run every few minutes. The output is JSON, read by the static front end.

* total number of changesets per tag
* total number of nodes/ways/relations per tag
* total number of roads/buildings etc per tag
* all of the above, plotted over time
* all of the above, but aggregated for GWU vs GMU tasks
* all of the above, per user
* map showing each users exact edits.

# Charts

osm-history will produce JSON files. We need static html/css/js to load this JSON and build charts. Bonus for updating in browser.

# Lessons

* Add collection to mongodb that is list of active changeset tags to collect. osm-meta-util will consult each request. This makes it more flexible to add/remove tags, without restarting the single changeset monitoring process.
* Add additional process to monitor OSMTM api, creation/completion of projects. Matches the active changeset list in mongodb to active projects in OSMTM, and active projects in osm-history configuration.
* Each OSMTM project has an osm-history config (perhaps), with a results directory. Another option would be to add ability to osm-history config to consult the OSMTM active project collection in mongodb, and run questions for all those.
* Need to merge all these changes with osm-history config, and rename ... osm-history is getting confusing. osm-epic!