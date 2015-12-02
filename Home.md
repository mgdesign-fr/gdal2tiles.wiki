Welcome to the gdal2tiles wiki!

# Improvements

## Manage direct output to jpeg

## Manage direct output to mbtiles
* Need to handle concurrency access on mbtiles file (which is an sqlite database)
** The solution seems to limit access to the sqlite database from only one thread/subprocess, and append "add" requests from other threads to a pool. Once a user defined required number of request is reached, we create a big request to the sqlite database which will "commit" changes.