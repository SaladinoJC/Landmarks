# RouteMapper

A Next.js application for creating and sharing tourist routes using an interactive map. This repository is an academic project with lightweight, file-based persistence.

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

## Additional documentation

[Original documentation in Spanish](README.es.md).
