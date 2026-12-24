# Toscane 2027

Static trip site. No build step and no framework: plain HTML, CSS and JavaScript, with Three.js from a CDN.

- Text on the site is in Dutch. Keep it that way.
- Trip details live in the `TRIP` object in `index.html`. Change content there, not in the HTML.
- `kaart-data.js` is generated map data. Don't edit it by hand.
- The site must work well on a phone.
- Never commit addresses, booking numbers, door codes or other private details.
- The owner is learning to code: explain choices simply and make small commits.
- To test, run `python -m http.server 8000` and check the page in a browser.
