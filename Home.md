
Usage
=====

1) Update the gitbook

```
npm install

#Update the database incrementally. The MESSAGE_HTML is a HTML file created by TG export
./scripts/inc-update-database.js MESSAGE_HTML database 

# Update gitbook
./scripts/convert-to-markdown.js database gitbook 

# Update Gitbook summary page
 ./scripts/gen-summary.js gitbook

# Commit and push
```

## Spin up Telegram API Server in local in the first time

1. Run `git clone git@github.com:xtrime-ru/TelegramApiServer.git`
1. Get app_id and app_hash at [my.telegram.org](https://my.telegram.org). Only one app_id needed for any amount of users and bots.
1. Fill app_id and app_hash in `.env.docker`.
1.  Start TelegramApiServer in cli on repo folder:
    * Start: `docker-compose up`
    * Start new shell and connect to docker container: `bash bin/docker-exec.sh`
    * Start another instance with different port inside new shell: `php server.php -p=9500 -s=session --docker -e=.env.docker`

## Scrap Telegram channel by TAS

1. Run `curl http://127.0.0.1:9503/api/getHistory/?data[peer]=@youarenotalonehk_live&data[limit]=100 > result.json`

## TODO Parse Telegram channel export result 