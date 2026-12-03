# Meetpoint

Find a fair meeting spot for your group — on **real roads**, not as-the-crow-flies.

Give it where each friend is, and Meetpoint computes the meeting point that minimises the longest journey (so nobody is left travelling far), then draws the route each of you would actually drive to get there.

## Features

- **Add friends** by searching any place (autocomplete) or by clicking / dragging pins on the map.
- **Fair** mode (minimise the longest trip) or **Efficient** mode (minimise total travel).
- Distances and routes come from the **road network** (OSRM), not straight lines.
- Reverse-geocoded meeting-point name and per-friend travel distances.
- **Shareable** — "Copy invite link" encodes everyone's location into the URL.

## How to run

It's a single static page — no build step, no API keys required.

1. Download `index.html` and open it in any browser, **or**
2. Visit the hosted version: <https://fsyahmi10.github.io/meetpoint/>

## Try it

Click **"Load KL example"** to reproduce the demo: four friends across Kuala Lumpur (Batu Caves, Sunway Pyramid, UCSI University, 1 Utama) meeting near KL Sentral.

## How it works

1. Sample candidate meeting spots on a grid over the friends' area (plus the centroid and each friend's own location).
2. Ask OSRM's distance-matrix API for the road distance from every friend to every candidate.
3. Score each candidate — **Fair** minimises the maximum distance; **Efficient** minimises the sum.
4. Refine once around the best spot, then draw each friend's route to it.

If the road API is unreachable, it falls back to straight-line (Haversine) distances so the app still works.

## Stack & data

- [Leaflet](https://leafletjs.com/) — map
- [CARTO basemaps](https://carto.com/basemaps/) — dark / light tiles
- [OSRM demo server](https://project-osrm.org/) — road routing + distance matrix
- [OpenStreetMap Nominatim](https://nominatim.org/) — geocoding

## Caveats

- Uses free public endpoints with rate limits; fine for personal use. For production, self-host OSRM/Nominatim or switch to a keyed routing provider.
- The meeting point is an approximation (grid search with one refinement), typically within roughly a kilometre of the true road-network optimum.
