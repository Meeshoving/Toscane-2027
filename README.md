# Toscane 2027

Trip site for a summer 2027 holiday in Tuscany for a group of eight: a 3D map of Italy, day trips, open decisions, a packing list and Italian phrases.

## Run it

It is a static site, so there is nothing to build. From this folder:

```
python -m http.server 8000
```

Then open http://localhost:8000. You need internet for Three.js and the fonts.

## Files

- `index.html`: the page, styling and code. Trip details are in the `TRIP` block.
- `kaart-data.js`: map data for the regions of Italy.
- `CLAUDE.md`: instructions Claude Code reads at the start of each session.
- `TODO.md`: ideas to build next.
