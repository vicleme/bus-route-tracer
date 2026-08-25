# Bus Route Tracer

*[Leia em Português](./README.pt-BR.md)*

A single-page, no-backend tool for manually tracing real-world bus routes on an
interactive map. Built because routing APIs rarely know the exact street a
local bus actually takes — so instead of guessing, you click the real path
point by point.

Everything is configurable from the UI: origin, destination, intermediate
stops, and any number of bus lines with their own color and direction. There
is no hardcoded location — the app starts empty and adapts to wherever you
need it.

## Features

- **Fully configurable locations** — set an origin, a destination, and any
  number of intermediate stops by clicking on the map or typing coordinates.
- **Custom bus lines** — add as many lines as you need, each with its own
  name, color, direction ("outbound" / "return", relabel as you like), and
  origin/destination points chosen from your configured locations.
- **Manual route tracing** — click point by point along the map to trace the
  exact path a line takes; drag points to adjust, click a point to remove it.
- **Per-line visibility and color** — toggle lines on/off, recolor them
  instantly, and filter by direction.
- **PNG export** — export the currently visible routes (map + legend) as a
  cropped, shareable image.
- **JSON backup/restore** — export your entire configuration (locations,
  lines, colors, traced routes) as a `.json` file, and re-import it later or
  on another device/browser.

## Getting started

No build step, no dependencies to install. This is a single HTML file that
loads Leaflet, leaflet-polylineDecorator, and html2canvas from public CDNs.

1. Download `index.html`.
2. Open it directly in a browser, or serve it with any static file server
   (e.g. GitHub Pages, or `python3 -m http.server`).

## Usage

1. Open the **⚙️ Locations and lines** panel.
2. Set your **origin** and **destination** (click "📍 Mark on map" inside the
   form, then click the map — or type latitude/longitude directly).
3. Add any **intermediate stops** the same way.
4. Add a **line**: give it a name, pick its "from" and "to" locations, a
   direction, and a color.
5. Click **✏️ Trace** next to the line and click along the map to draw its
   real path. Save when done.
6. Use the direction filters, the PNG export, and the backup buttons in the
   floating control at the bottom-left of the map as needed.

## Data & privacy

All data lives in your browser's `localStorage` — nothing is sent to a
server. Use the **Export backup** button to save a plain-text `.json` copy of
your configuration (useful before clearing browser data, or to move your
setup to another device), and **Import backup** to restore it.

## Example

[`examples/backup-tracados-casa-fatec-2026-08-25.json`](./examples/backup-tracados-casa-fatec-2026-08-25.json)
is a real-world backup — a home-to-college commute with 9 bus lines across
9 stops — that you can import to see the app populated with actual data.

Here's what the PNG export looks like with that data loaded — outbound (home
→ college) on the left, return (college → home) on the right:

<p>
  <img src="./examples/casa-fatec-ida.png" alt="Outbound routes: home to college" width="49%">
  <img src="./examples/fatec-casa-volta.png" alt="Return routes: college to home" width="49%">
</p>

## Tech stack

- Vanilla JavaScript, HTML, CSS — no framework, no build tooling.
- [Leaflet](https://leafletjs.com/) for the map.
- [leaflet-polylineDecorator](https://github.com/bbecquet/Leaflet.PolylineDecorator) for direction arrows on traced lines.
- [html2canvas](https://html2canvas.hertzen.com/) for PNG export.
- [OpenStreetMap](https://www.openstreetmap.org/) tiles.

## License

MIT — see [LICENSE](./LICENSE).
