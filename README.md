# Argus

An all-source common operating picture for Canberra, Australia — live aircraft,
weather, rain radar, and emergency-service incidents on one map, with a history
recorder so you can scrub back through time. Think Palantir, but cheap: every
data source is free.

Named for [Argus Panoptes](https://en.wikipedia.org/wiki/Argus_Panoptes), the
hundred-eyed watchman of Greek myth.

![version](https://img.shields.io/badge/version-0.12-blue)
![status](https://img.shields.io/badge/status-beta-orange)

## What it shows

- **Aircraft** within 60 NM of Canberra via ADS-B ([adsb.lol](https://adsb.lol)),
  coloured by altitude, military airframes flagged red. 12 s refresh. Click a
  plane for its route, airline, owner and photo ([adsbdb](https://www.adsbdb.com),
  looked up on click and cached). Optionally merges your **own receiver**: set
  `LOCAL_ADSB_URL` in `.env` to a readsb/dump1090 `aircraft.json` on your
  network — fresher positions win, and it keeps the layer alive if adsb.lol
  goes down. Aircraft glide between updates (dead reckoning along track at
  ground speed, capped at 30 s), and clicking one draws its current flight
  leg — where it took off from — from [adsb.lol](https://adsb.lol) traces.
  Tracked aircraft keep their leg, refreshed every minute.
- **Current weather** for Canberra ([Open-Meteo](https://open-meteo.com)).
- **Rain radar** overlay ([RainViewer](https://www.rainviewer.com)).
- **Live emergency incidents** — fires, ambulance callouts, rescues — from the
  [ACT Emergency Services Agency](https://esa.act.gov.au) dispatch feed
  (CC-BY 4.0, updated every 60 s).
- **Traffic flow** ([TomTom](https://developer.tomtom.com), optional) —
  green/amber/red road congestion. Needs a free API key in `.env`
  (`TOMTOM_API_KEY=...`); the layer is off by default and simply stays
  unavailable without one.
- **Fire hotspots** ([NASA FIRMS](https://firms.modaps.eosdis.nasa.gov),
  optional) — VIIRS satellite thermal detections from the last 48 h, sized
  by fire radiative power. Needs a free map key in `.env`
  (`FIRMS_MAP_KEY=...`).
- **NSW fires** — [NSW RFS](https://www.rfs.nsw.gov.au) major incidents
  around the ACT border region, coloured by official alert level (the
  "Fires Near Me" feed).
- **Power outages** — [Evoenergy](https://www.evoenergy.com.au/Outages) (ACT)
  and [Essential Energy](https://www.essentialenergy.com.au) (surrounding NSW)
  current outages plus works scheduled in the next 7 days: outage-footprint
  polygons and pins coloured by severity (unplanned / active planned /
  scheduled).
- **Live transit** — Canberra light rail vehicle positions (15 s refresh),
  decoded from Transport Canberra's GTFS-realtime feed with a minimal
  built-in protobuf parser — no dependencies. Live buses hook in once
  MyWayPlus API credentials are added to `.env` (`TC_VP_URL` +
  `TC_AUTH_BASIC`); keys come from the Transport Canberra developer portal.
- **BOM warnings** — current [Bureau of Meteorology](https://www.bom.gov.au)
  warnings for the Canberra area (fire weather, severe weather, total fire
  bans, flood, sheep graziers…), shown as a colour-coded sidebar banner
  ranked by severity. No key needed.
- **Local news** — RiotACT and Canberra Times headlines, merged and
  time-sorted in the sidebar.
- **Address search** — type an address to geocode it (via
  [Nominatim](https://nominatim.openstreetmap.org), biased to the Canberra
  region) and fly the map to it with a marker.
- **Defence & surveillance** (off by default) — military land and facilities,
  and automatic number-plate-recognition cameras, as mapped in
  [OpenStreetMap](https://www.openstreetmap.org) via the Overpass API.
  Community data, refreshed weekly: it shows what contributors have tagged,
  not an official register.
- **Critical infrastructure** (off by default) — data centres, dams and
  water treatment, substations and power plants, telephone exchanges and
  comms towers, and hospitals, as mapped in OpenStreetMap, colour-coded by
  sector.
- **Satellite pass** (off by default) — recent 30 m true-colour imagery from
  NASA's Harmonized Landsat Sentinel-2 (HLS), pick any pass from the last
  45 days (cloud % and partial coverage shown). Tiles from
  [NASA GIBS](https://earthdata.nasa.gov/gibs); no key needed. Useful for
  before/after around fires and hazard-reduction burns. **Compare ⇆**
  swipes the chosen pass against any other pass, or against the undated
  Esri reference imagery, with a draggable divider.
- **Emergency squawks** — aircraft squawking 7500 / 7600 / 7700 (or
  reporting an ADS-B emergency status) get a pulsing red halo, a feed
  event and a notification. `lifeguard` (routine medevac priority) is
  shown in the popup but never alerts.
- **My files** — drop a GeoJSON, GPX or KML file on the map (or use
  "+ add file") to overlay it. Parsed in the browser and kept in
  localStorage; nothing is uploaded.
- **Basemaps** — dark (CARTO), street (OSM), or satellite (Esri imagery).
- **Entity tracking** — pin an aircraft, bus, or incident from its popup:
  highlight ring, longer trail, camera follow, and feed alerts when it
  changes status or goes dark.

## Running it

```sh
python3 serve.py
```

Then open <http://localhost:8899/poc.html>. No dependencies beyond Python 3
and a browser. A `docker-compose.yml` is included for running it on a
homelab box (put API keys in `.env` next to the app files).

(`poc.html` also works opened directly as a file, but the ESA incident layer
needs `serve.py` — the upstream feed sends no CORS headers, so the little
server relays it.)

### Exposing it beyond localhost

Argus brokers two things that cost real money or real GPU time: TomTom traffic
tiles (metered key, daily free-tier allowance) and the Ollama SITREP. Anyone
who can reach the server can spend both, so if it is reachable by anyone other
than you, review these. All are optional and read from `.env` or the
environment; the defaults are already applied.

| Setting | Default | What it does |
|---|---|---|
| `TOMTOM_DAILY_TILE_BUDGET` | `40000` | Upstream tile fetches per UTC day. Over budget the proxy serves whatever is already cached and stops calling TomTom until the day rolls over. |
| `TOMTOM_TILE_CACHE_MAX` | `4000` | Cap on cached tiles, oldest evicted first. |
| `GEOCODE_CACHE_MAX` | `2000` | Cap on cached geocoder results (keyed by search text). |
| `RATELIMIT_TOMTOM_PER_MIN` | `240` | Per-IP tile requests per minute. A wide pan is easily 30–40 tiles, so keep this generous. |
| `RATELIMIT_SITREP_PER_MIN` | `6` | Per-IP SITREP requests per minute. |
| `RATELIMIT_GEOCODE_PER_MIN` | `20` | Per-IP address searches per minute. |
| `TRUSTED_PROXY_PEERS` | `127.0.0.1,::1` | Peers whose `CF-Connecting-IP` / `X-Forwarded-For` header is believed. |
| `COP_ALLOWED_HOSTS` | unset | Optional Host allowlist (comma-separated names, no ports) against DNS rebinding. Unset accepts any Host. |
| `COP_ALLOWED_ORIGINS` | unset | Other browser origins (`host[:port]`) allowed to call the API. The page's own origin always may. |

Set any rate limit to `0` to disable it.

**Two things these are not.** They are per-IP, per-process, in-memory guards —
they reset on restart and do nothing about a distributed source. And they are
**not billing caps**: for hard spend protection set a budget with the provider
(TomTom developer dashboard).

**Only a fixed list of static files is served** (`STATIC_FILES` in
`serve.py`: the page, the vector style, the manifest and icons). The app
directory also holds `.env` and the source, and the stdlib file handler
would otherwise hand those to anyone who asked. Requests made by *other*
websites through a visitor's browser are refused (403).

`TRUSTED_PROXY_PEERS` matters behind a tunnel. A Cloudflare tunnel connects
from loopback, so without it every tunnelled request shares one rate-limit
bucket and the per-IP limits mean nothing. It is deliberately a short list:
the forwarded-IP headers are caller-supplied and trivially spoofed by anyone
who can reach the port directly.

### Layer watch

Feeds rarely fail loudly. They keep answering 200 OK with a layer that has
quietly gone hollow: an outage map with one utility missing, an incident
feed that stopped carrying ambulance calls. Argus watches the feature count
of each layer (and each part of one, like Evoenergy inside power), learns
from its own 72 h history how long each is normally empty (aircraft at 3 am
are, ambulance calls never are), and raises an alarm when a layer stays
empty longer than that, or when an upstream keeps failing for over an hour.
Alarms show as a red banner above the health dots and as feed events (with
a desktop notification if those are on); `/health/watch` has the details.
Feeds where empty just means quiet (fires, quakes, BOM warnings) aren't
watched. Optional Telegram delivery: set `TELEGRAM_BOT_TOKEN` and
`TELEGRAM_CHAT_ID` in `.env`. Tunables: `WATCH_EMPTY_FLOOR_MIN` (default 30)
and `WATCH_FAIL_MIN` (default 60). State lives in `layer-watch.json` next to
the history DB; delete it to forget a layer that has legitimately gone away.

### Feed resilience

Each upstream feed caches its last good response and keeps serving it if a
refresh fails, for up to `STALE_MAX_SECONDS` (1 h). A blip upstream no longer
empties the layer; a feed that stays dead past the window goes back to
erroring, so it still surfaces as broken rather than silently serving history.

## Roadmap

- **Phase 2** — proper backend (FastAPI container), live buses via the
  MyWayPlus GTFS-realtime API (needs an approved developer key).
- **Phase 3** — alert rules (loitering aircraft, incidents near a watchpoint,
  storm cells inbound), per-decision saved views. *(Time slider done in v0.01:
  the incident layers are recorded to a local store and can be replayed.)*
- **Someday** — a local RTL-SDR receiver as a first-party ADS-B sensor, and a
  Meshtastic mesh layer for own-network tracking.

## Data attribution

Aircraft data from adsb.lol community receivers. Weather by Open-Meteo
(CC-BY 4.0). Radar tiles by RainViewer. Incident data © ACT Emergency Services
Agency (CC-BY 4.0) and © State of New South Wales (NSW Rural Fire Service).
Outage data © Evoenergy and © Essential Energy, relayed from their public
outage maps. Transit vehicle positions sourced from Transport Canberra.
Weather warnings © Bureau of Meteorology. Geocoding © OpenStreetMap
contributors via Nominatim. Base map © OpenStreetMap contributors, © CARTO.
Air quality data © Australian Capital Territory (CC-BY 4.0, via
data.act.gov.au). Road closure data © Transport Canberra and City Services —
Roads ACT (CC-BY-SA 4.0). Earthquake data © Commonwealth of Australia
(Geoscience Australia, CC-BY 4.0). Aircraft routes, types and photos from
adsbdb (aircraft data via PlaneBase, photos via airport-data.com). Defence
sites and ALPR camera locations © OpenStreetMap contributors (ODbL), via
Overpass. Satellite imagery: NASA Harmonized Landsat Sentinel-2 (HLS),
served by NASA GIBS. Layer ideas for adsbdb enrichment, local receivers,
OSM military/ALPR context and HLS imagery came from
[God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) (MIT).

Incident data can affect life and property decisions — treat this as a hobby
visualisation, not an emergency information service. Use official sources
(esa.act.gov.au, BOM) for anything that matters.
