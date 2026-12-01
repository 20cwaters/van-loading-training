# Van loading training

An interactive 3D practice tool that teaches new delivery drivers how to load their van: LIFO tote walls, the quick-start bags, and oversize packages in a U grouped by hundreds. Drivers work from a practice phone that lists their bags and oversize, load everything into the van, then swipe to finish to get graded.

Two vans are included:

- **Ram van** (default): side door, front shelf, tote wall against the rear doors.
- **U-Haul**: rear roll-up door only, tote wall against the cab wall. Open it directly with `#uhaul` at the end of the link.

## Hosting

Everything is in a single `index.html` with no build step. Three.js and cannon.js load from public CDNs.

On Render: **New → Static Site**, connect this repo, leave the build command empty and set the publish directory to `.`.

To try it locally, open `index.html` in a browser, or serve the folder with any static server (for example `npx serve .`).
