# Manavta Projects in Nepal — Interactive Map

An interactive terrain map of Nepal that shows where [Manavta Project](https://www.manavtaproject.org) works. Select a marker or a project card to fly to that location, read a short description, and open the project's page.

## Features
- Stylised SVG terrain map of Nepal with nearby rivers, cities, peaks and borders
- Project markers that zoom smoothly to each location, with a typed description and a "See more" link
- Zoom with the + / − / ⌂ buttons, by clicking the map and scrolling, or by pinching on touch screens
- Project cards below the map
- A single self-contained `index.html` file with no build step. Google Fonts is the only external resource.

## Usage
Open `index.html` in a browser, or host it with GitHub Pages:
**Settings → Pages → Deploy from branch → `main` / root**.

To embed it on a Squarespace page, paste the contents of `index.html` into a Code block. The stylesheet already includes rules that trim the section padding Squarespace adds.

## Editing projects
Projects are defined in the `PROJECTS` array in the script. Each one has a `name`, `place`, `lon`/`lat` and `url`, plus an optional `side` setting (`1` or `-1`) that picks which side the label sits on. Descriptions live in the `DESC` object, keyed by project name.
