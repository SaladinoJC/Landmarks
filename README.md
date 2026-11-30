# RouteMapper

A Next.js application for creating and sharing tourist routes using an interactive map. This repository is an academic project with lightweight, file-based persistence.

## Preview

![Sample coastal route with three stops, map markers, and a shareable route ID](docs/images/route-demo.png)

Actual application running locally with a fictional visitor and an example walking route in Mar del Plata. Map data © OpenStreetMap contributors. This is a local demonstration, not a hosted demo.

## Features

- Place points of interest on a Leaflet/OpenStreetMap map.
- Search locations through Nominatim.
- Reorder, edit, or remove stops while updating the route line.
- Save routes as individual JSON files.
- Share a route through a `/view-route/:id` link.

## Stack and design

Next.js App Router, React, TypeScript, Leaflet, and OpenStreetMap.

Routes are stored under `data/routes/`. The app uses a browser-local UUID and display name for attribution instead of full account authentication. This is a simplified project design, and shared route links can be opened without signing in.

## Run locally

Requires Node.js and pnpm.

```sh
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

Enter a display name on the dashboard, add at least two points of interest, and save the route. Copy its link to share it.

The server needs a writable filesystem for route persistence. Deleting route JSON files removes the corresponding stored routes.

## Verification

Use a separate local checkout and fictional routes for testing:

1. Enter a display name and create a route with at least two stops.
2. Save it, then open its shared URL in a separate browser session.
3. Edit and reorder stops, save, and reload to check file persistence.
4. Try an unknown route ID and confirm that an error is shown.

The repository does not currently define an automated test command. The screenshot demonstrates a locally rendered route; it does not establish full test coverage. The current dependency manifest mixes React 18 with React DOM 19; the local screenshot run used `npm install --legacy-peer-deps`. Dependency alignment remains a separate maintenance task.

## Additional documentation

[Original documentation in Spanish](README.es.md).
