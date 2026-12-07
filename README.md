# Weather App

Real-time conditions and a five-day forecast for any city, with an interactive
weather map. Built with React and Tailwind CSS on top of the OpenWeather API.

**Live demo:** https://sabir-abdalla.github.io/weatherapp/

![Weather App](screenshot.jpg)

## What it does

- **Search any city** by name; an unknown place shows a clear error instead of an
  empty screen.
- **Current conditions** — temperature, description, feels-like, daily high and
  low, humidity, wind, pressure and visibility, plus the city's local date and
  time (the API timezone offset is applied, not the visitor's clock).
- **Extended forecast** — the free OpenWeather three-hour forecast is grouped into
  per-day highs and lows with the icon closest to midday, and can be switched to
  an hourly view.
- **Interactive map** — a Leaflet map centred on the searched city with an
  OpenStreetMap base layer, OpenWeather cloud and precipitation overlays, and a
  marker labelled with the city.
- **Day/night artwork** chosen from the weather icon code, a responsive layout and
  metric units throughout.

## Tech stack

| Area | Tools |
|---|---|
| Interface | React 18 (Create React App, `react-scripts` 5) |
| Styling | Tailwind CSS 3 with custom SVG/PNG weather artwork |
| Data | OpenWeather API — current weather and 3-hour forecast — via Axios |
| Map | Leaflet and `react-leaflet`, OpenStreetMap tiles, OpenWeather overlay tiles |
| Dates | `date-fns`, with the city timezone applied |
| Icons | `react-icons` |
| Deployment | `gh-pages` publishing to GitHub Pages |

## Run locally

Requires Node 18+ and a free [OpenWeather API key](https://openweathermap.org/api).

```bash
npm install
echo "REACT_APP_OPEN_WEATHER_API=your_api_key_here" > .env
npm start
```

Open http://localhost:3000. `npm run deploy` publishes a production build to
GitHub Pages.

The key is read from `REACT_APP_OPEN_WEATHER_API` at build time and `.env` is
gitignored, so no credentials are committed. The live build has its own key baked
in when it is deployed.
