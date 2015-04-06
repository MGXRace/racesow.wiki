# Overview

All servers are managed using the Ansible scripts at [MGXRace/utilities](https://github.com/MGXRace/utilities). What follows is a high-level overview of the setup.

# Web Server
Django server responsible for storing and calculating player and map statistics. It uses a REST API and serves as the intermediary between game servers and database.

## Celery Workers
Responsible for performing expensive calculations for the web server. Currently they update player statistics. In the future, they may also handle uploaded maps, demo recording, and other tasks.

# Game Server
A gameserver is a public Warsow server running the racesow mod. Each gameserver needs a static ip, a warsow.net sv_mm_authKey, rs_statskey (usually matches sv_mm_authkey), and AWS access/secret key to sync with the map pool (see below).

# Map Pool
Maps are hosted on Amazon S3