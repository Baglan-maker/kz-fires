# kz-fires

Telegram alerts about fires near you in Kazakhstan, built on NASA satellite hotspots, with gas flares and factories filtered out.

> Personal project, not an emergency service. If you are in danger, call 112.

## Why

NASA FIRMS publishes hotspots from the VIIRS instruments a few times a day for the whole planet. After the June 2023 forest fire in Abai region I wanted something simple: a bot that writes to you when the satellite sees fire within 15 km of your village.

It turned out the hard part is not the bot. A large share of hotspots in Kazakhstan are not fires. There are oil and gas flares all over Atyrau and Mangystau, the steel works in Karaganda, the ferroalloy plant in Aksu, cement works, burning coal in open-pit mines. They light up the same pixels night after night, and in a quiet year like 2024 they are about a third of all detections. Forward every hotspot and you mostly end up reporting the local refinery.

So most of the work went into two things: a mask that removes permanent heat sources, and a way to check whether it actually works.

## How it works

Every few minutes the service pulls fresh detections from the FIRMS API and keeps the ones inside the country border. Points that fall into the mask are dropped. The rest are grouped into fires: two detections belong to the same fire if they are within 2 km and 12 hours of each other, and a fire stays open until it has been quiet for 48 hours.

For each subscriber the bot looks at the distance to the nearest point of the fire, which side it is on, and whether the wind (from Open-Meteo) is blowing from the fire toward them. A few plain rules then decide between a message, an update or silence. The fire needs at least 2 points, the data has to be less than 12 hours old, and nobody gets more than 3 messages a day. For the same fire you only hear again if it doubles in size or the wind turns toward you.

The mask is a grid of 2 km cells in an equal-area projection. A cell is masked if, during the three years before the season, it had at least 5 detections spread across at least 3 different months. A flare burns all year. A steppe fire usually burns once. A field gets burned every year, but in the same month or two. Neighbouring cells are masked too, since VIIRS pixels can land a few hundred metres off.

Where things live:

- `src/kzfires/sources/firms.py`: FIRMS client and loading into PostGIS. Re-running the same window inserts nothing new, and the API key never ends up in logs or error messages.
- `src/kzfires/core/`: the mask, fire grouping, distance and wind, the send/skip decision, source health.
- `src/kzfires/eval/`: sampling points for labeling, metrics with Wilson intervals and bootstrap.
- `src/kzfires/retro.py`: replaying a whole season pass by pass.
- `src/kzfires/bot/`: the Telegram bot.

## Does the mask work?

To check it I needed ground truth that does not come from FIRMS itself. Each sampled hotspot was labeled from Sentinel-2 images taken before and after the overpass (natural colour, a SWIR composite that shows heat and burn scars, and the dNBR burn index), plus land cover from ESA WorldCover and any industrial sites nearby in OpenStreetMap. The FIRMS fields the mask and baselines rely on were hidden during labeling. There are four classes: wildfire, crop or stubble burning, permanent source, and can't tell.

The order mattered. The mask was tuned on the 2023 season (100 points), and the rule for picking the winning settings was written down before the search. The chosen config was frozen with a hash. Then 200 points from 2024 and 2025 were labeled and tagged in git (`labels-v1`) before being scored against the mask, and the scoring was run once.

Results on 2024 and 2025 (200 points, 95% Wilson intervals in brackets):

| Filter | Permanent sources removed | Fires lost | Fires among kept points |
|---|---|---|---|
| no filter | 0 of 60 | 0 of 107 | 107 of 167, 64% [57–71] |
| FIRMS `confidence = low` | 3 of 60 | 6 of 107 | 101 of 158, 64% [56–71] |
| FIRMS `type = 2` | 25 of 60, 42% [30–54] | 0 of 107 | 107 of 142, 75% [68–82] |
| this mask | 44 of 60, 73% [61–83] | 7 of 107, 7% [3–13] | 100 of 116, 86% [79–91] |

FIRMS marks static sources with `type = 2`, but only in the archive. The live feed has no such field, so it can't be used for alerts. It is in the table as a reference point.

On 2023, where it was tuned, the mask looked better: 29 of 32 sources removed and 2 of 54 fires lost. Some drop was expected after picking one setting out of 54 on 86 points. I was aiming to lose no more than 5% of fires and got 7%.

The lost fires were not where I expected. I assumed they would be fires next to factories. Instead, 4 of the 7 came from a single reed marsh at the edge of the Volga delta in Atyrau region, which burned in April 2024 and again in October 2025. Two more were rice paddies on the lower Syr Darya. Places like these burn every year and in different months, so by detection history alone they look just like a flare. Excluding wetlands from the mask is the obvious fix, but judging it fairly would need a new test season, so it is not in these numbers.

Two more details. The sample is stratified on purpose (more points from the west and from forests than chance would give), so I also weighted precision by how common each stratum is in the full season: 90% [82–97] with the mask against 63% [49–77] without. And 33 of the 200 points were "can't tell", usually because of clouds or snow on the after image. They are left out above. If all of them were errors, precision with the mask would be 71%; if all were fires, 89%.

## How many messages would people get

I replayed both seasons for 300 random settlements from OpenStreetMap, each with a 15 km radius.

| Season | Messages | Settlement-days with a message | Worst day | Per settlement over the season (median / top 5%) |
|---|---|---|---|---|
| 2024 | 871 | 0.7% | 3 | 1 / 12 |
| 2025 | 2 233 | 1.6% | 3 | 4 / 27 |

2025 was a bad fire year, and the limit of 3 messages a day kicked in 323 times.

## Abai, 8 June 2023

I replayed the archive around that fire, with every settlement within 30 km of the first detections as a subscriber. The first two messages would have gone out at 06:08 UTC to two villages about 14 km away, when the fire was still just 2 hotspots. The main burn came around 20:00–21:00 UTC, and by 20:52 13 of the 23 settlements had a message.

This replay uses the cleaned-up archive, not the feed that was actually available that day. With a 3-hour data delay the same messages arrive 3 hours later.

## Something the live feed showed

In November 2026 the near-real-time feed from the SNPP satellite stopped after 2 November and was still empty in December, while the API kept answering normally with zero rows. A check like "did the last request succeed" would say all is well. The service tracks two things separately, when the API last answered and when new rows last arrived, and marks a source as degraded after 24 hours with nothing new.

## The bot

Commands: `/start` (send your location, pick 5, 15 or 30 km, agree to storing it), `/status`, `/stop` and `/demo`. `/demo` replays the Abai fire as example messages.

Live polling (`make live`) already stores fresh detections and tracks source health. Connecting it to sending real alerts is the next step.

Every message says how old the data is, that it is unofficial and to call 112 in danger, and that the data comes from NASA FIRMS. The template won't build a message without those lines, and there's a test for it. Messages don't give probabilities and don't predict when a fire will reach you. Your location is rounded to about 1 km, is never written to logs, and is deleted with `/stop`.

## Running it

You need Python 3.12 and Docker. Copy `.env.example` to `.env` and add a FIRMS map key and a Telegram bot token. The database runs in Docker on port 5433.

```
make setup     # virtualenv and dependencies
make db-up     # PostGIS and migrations
make border    # load the Kazakhstan border
make test      # runs on fixtures, no network
make ingest    # one FIRMS poll
make live      # poll every 3 minutes
make bot       # start the bot
make report    # mask metrics on 2023
make retro     # 2024/2025 replay and the Abai case
```

Yearly FIRMS files for Kazakhstan go into `data/archive/` as `viirs-snpp_{year}_Kazakhstan.csv` and `viirs-jpss1_{year}_Kazakhstan.csv`.

## Limitations

- I haven't talked to anyone who would use this: residents, rangers or emergency services.
- 300 labeled points, labeled once, with no second person to compare against. From satellite images you often can't tell a planned stubble burn from one that got out of hand, so both count as fires.
- The mask can't tell a factory from a marsh that burns every year.
- The replays use the archive. The live system uses near-real-time data, which arrives later and sometimes differs.
- Wind comes from a 0.25° weather grid, not a station next to you.
- It runs on a laptop. No hosting, no uptime history.

## Data

- NASA FIRMS, VIIRS 375 m (SNPP, NOAA-20)
- Copernicus Sentinel-2 L2A via Element 84 Earth Search (contains modified Copernicus Sentinel data)
- ESA WorldCover 2021, CC BY 4.0
- Open-Meteo, CC BY 4.0
- © OpenStreetMap contributors, ODbL
- Natural Earth, public domain
