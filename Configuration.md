Configuration of OSM Detective is done in a single TOML file
called `conf.toml` which should be at the root of the project filesystem. A sample is available in repo. Try copying and modifying it for minimum errors.

## Required
### [pyrogram]
- `api_id`: Telegram API. It can be received [here](https://my.telegram.org/apps)
- `api_hash`: Telegram API. It can be received [here](https://my.telegram.org/apps)
- `bot_token`: Telegram bot token. Telegram robot to be used for sending posts. Can be received via [BotFather](https://t.me/BotFather)
- `telegram_gen_channel`: A Telegram channel where information about all changesets will be posted to
- `telegram_sus_channel`: A Telegram channel where only information about suspicious (high [importance grade](/dearrude/osm-detective/wiki/Importance-Grade)) changesets will be posted to

### [app]
- `fetch_intervals`: Intervals (in **minutes**) which new data about changesets will be fetched
- `prometheus_port`: Prometheus port to be exposed
- `border`: Area (country/state) whose changesets will be fetched. Here's a [list](https://github.com/DearRude/osm-detective/tree/master/assets/borders) of regions.
- `language`: Language to which the data report will be parsed to. Currently, only `en`, `de` and `fa` is supported

### [validator]
- `common_editors`: A list of common editors. Any editor otherwise will raise the [importance grade](/dearrude/osm-detective/wiki/Importance-Grade) of the changeset
- `comment_sus_words`: A list of suspicious words in changeset comment
- `source_sus_words`: A list of suspicious words in changeset source
- `important_ids`: OSM entity (node/way/relation) IDs that modifying/deleting them will raise the grade of changeset importance
- `important_tags`: OSM tags that if create/modify/delete them will raise the [grade](/dearrude/osm-detective/wiki/Importance-Grade) of changeset importance
- `important_names`: OSM entity names that if create/modify/delete them will raise the grade of changeset importance

## Optional
### [pyrogram.proxy]
- `host`: SOCKS5 proxy host to be used by pyrogram 
- `port`: SOCKS5 proxy port to be used by program

### [api]
To avoid affecting the service level of OSM, try using 3rd party [API providers](https://wiki.openstreetmap.org/wiki/Commercial_OSM_Software_and_Services)