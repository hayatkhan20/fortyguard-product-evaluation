# Product feedback

I had used FortyGuard during the hackathon. This time, I put myself in the place of a new customer and went through the dashboard, API, and MCP from the beginning.

## Temperature Dashboard

On my first visit, the basemap was dimmed and showed “For development purposes only.” I searched for Phoenix in the Go to box, and the map stayed at the same view. When I checked again two days later, I could use the map and review the [heatmap in Frederick, Maryland](screenshots/dashboard-frederick-heatmap.webp).

I could see the warmer and cooler parts of the area on the classed heatmap and check each color against the temperature range in the legend. When I opened Task Progress, it [covered part of the legend](screenshots/dashboard-legend-overlap.webp). The [Go to box](screenshots/dashboard-location-search.webp) also kept taking up map space after I had finished searching.

1. Make the Go to box collapsible so I can close it after finding a location and open it again when needed.
2. Make the temperature legend draggable so I can keep it visible while checking Task Progress.
3. Add a Show/Hide toggle beside each [active heatmap](screenshots/dashboard-active-heatmap.webp). I could check the streets underneath and show the same heatmap again with its settings.

The [destination pin](screenshots/dashboard-route-pin.webp) was hard to see against the red route. I would give it a distinct color. I would also add map rotation for times when it helps to follow a route or look at an area from a different direction.

## Temperature API

I submitted a heatmap with `POST /v1/heatmap` in Postman. It returned HTTP 200 and an `activity_id`. I used that ID in `GET /v1/status/{activity_id}` and got HTTP 200 with the status `Completed` and a GeoJSON `FeatureCollection` in `data.result.map_data`. Those two endpoints covered the heatmap workflow I tested. I would add examples for the processing and failed statuses so developers know what to expect when checking a job.

I found some of the wording in the introduction heavy. As a developer, I wanted to see where to put the API key, how to make a first request, and what response to expect. One thing I learnt at the hackathon was to keep the solution simple. I would lead with a working request and explain the technical terms as they come up.

A workflow diagram beside the written steps could show the POST request, the activity ID, the GET request, and the GeoJSON result. A 3–4 minute Postman video could show the same steps.

## Temperature MCP

I tested the MCP first with Python and then with Codex CLI on Windows. Codex showed 11 FortyGuard tools after I connected it. I asked for the highest hourly apparent temperature in Phoenix at 33.4484, −112.074 on September 20, 2025, with a 35 °C reference temperature. Codex used `env_params` and reported 39.7 °C at 2:00 p.m. MST. That matched my Python result.

The API key worked in my direct PowerShell test, which returned HTTP 200. Codex showed “authentication required” and loaded zero tools. Starting Codex from the same PowerShell window with `codex.cmd --no-daemon` got it working for me.

I would add a short Windows setup and troubleshooting example, and put a link to the existing Fortyguard Intelligence app in ChatGPT in the quickstart. A diagram and a few short videos beside the text could show how to connect, run a first question, and read the result.
