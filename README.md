# Cornerbook

[Open the live demo](https://lavssosa.github.io/cornerbook/)

A fictional fight-studio booking interface built with semantic HTML, CSS and vanilla JavaScript. No build step, external packages, fonts, analytics, accounts, API, payments or real bookings. The illustrated ring is an original local SVG. Coaches and schedule data are fictional.

## Run locally

Open `index.html` in a browser. For predictable storage behavior across browsers, serve the folder locally instead:

```bash
python -m http.server 8080
```

Open `http://localhost:8080`. The unbuilt files also work on any static host (including GitHub Pages) if placed together.

## Try it

1. Filter the sample week by discipline, day and class level.
2. Select **Book a spot** on a session and confirm. Open **My bookings** to see it.
3. Refresh the browser. The booking stays in local storage on the same origin.
4. Cancel the session from **My bookings** and confirm. The full Thursday class is intentionally unavailable.

Booking only stores a list of sample session IDs on your device. It does not collect names, send messages, sync across devices or represent real availability. If storage is unavailable, the demo still works in memory until refresh.

## Files

- `index.html` — navigation, filtering controls and booking confirmation.
- `style.css` — responsive visual design and keyboard focus styling.
- `app.js` — sample timetable, filters, confirmation, and local persistence.
- `assets/` — local brand mark and ring artwork.
