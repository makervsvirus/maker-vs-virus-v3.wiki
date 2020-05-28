Current Task is to integrate new theme into existing live version. The new theme will use short codes to make it easier for editors to manage content without modifying source code. It also includes design updates drafted in sketch cloud: https://www.sketch.com/s/7762b3fe-3525-40bf-a4fc-1a390097afcd/a/qZP17n#Inspector

# Architecture
## Techstack
1. wordpress
1. php
1. docker
1. js
1. css
1. html
1. bash
1. ...

## System overview
* wordpress
* mariadb 
* reverse proxy -> traefik uses acme for letsencrypt
* cloudflare for caching and ddos-prevention

## components
* wordpress plugin
** mainly responsible for the map app?
** provides two new page types 
* wordpress theme
** design/layout of website

# Infrastructure
## Server
* Linux Server
** rent at netcup by @Simso / Hammertime Kassel
### staging environment
https://test.makervsvirus.org
...
### Live Environment
https://www.makervsvirus.org
...

## Deployment
Staging environment is updated every 10minutes by polling script on server. github is polled and checked for new versions.
Live Environment is updated manually.

## Repositories
see https://github.com/makervsvirus/
...

# Organisation
## Team
members in #platform-dev in slack.
## Meetings
poll ongoing to create a reoccuring weekly: https://framadate.org/MThd5ttYxGhvTKBx
## Work packages
atm tracking via issues in github