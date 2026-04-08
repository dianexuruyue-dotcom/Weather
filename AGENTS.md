# AGENTS.md

## Cursor Cloud specific instructions

This is a **static HTML/CSS/JS weather forecast website** with no build system, no package manager, and no backend. All weather data is hardcoded in the HTML files.

### Running the dev server

Serve the workspace root as static files:

```bash
python3 -m http.server 8080 --directory /workspace
```

Then open `http://localhost:8080/` in the browser. No build step or dependency installation is needed.

### Key pages

- `index.html` — Main dashboard (hourly, 7-day, 30-day forecasts, weather alerts, recommendations)
- `7-day-weather-forecast.html` — Dedicated 7-day forecast
- `today-weather-forecast.html` — Today's weather
- `air-quality-index.html` — Air quality index
- `uv-index.html` — UV index
- `weather-alert.html` — Weather alerts
- `weather-radar-map.html` — Radar map
- `about.html`, `privacy-policy.html`, `terms-of-use.html` — Info pages

### Lint / Test / Build

There are no linting tools, test frameworks, or build steps configured in this repository. Validation is done by manually opening pages in a browser.

### Notes

- The site calls `https://ipapi.co/json/` for IP geolocation and falls back to browser geolocation, then to "New York, NY" if both fail. These external APIs are optional; the site works fully without network access to them.
- `assets/css/styles.css` (~45 KB) and `assets/js/main.js` (~29 KB) contain all shared styles and logic.
