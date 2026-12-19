# Weather News Dashboard

## What it does

A single-page weather and news dashboard in one HTML file, with a liquid-glass design, floating gradient orbs and 3D tilt effects on the cards. The interface is in Italian.

It shows:

- the current temperature, humidity and wind speed for a city you search for (Rome is loaded by default);
- the five latest headlines from the ANSA RSS feed, each linking to the full article.

Weather data comes from the free [Open-Meteo](https://open-meteo.com/) APIs. No API key and no build step are required.

Live demo: <https://lxrelove.github.io/weather-news-dashboard/>

## Requirements

- a modern web browser with JavaScript enabled;
- an internet connection, to load weather data and headlines;
- optionally, Python 3 or any other static file server, if you prefer serving the page over `http://localhost` instead of opening the file directly.

There is nothing to install and no dependencies to download: the CSS and JavaScript are embedded in `index.html`.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/lxrelove/weather-news-dashboard.git
   cd weather-news-dashboard
   ```

2. That is all: the folder contains the ready-to-use `index.html` and this README.

## Running it

Choose one of these options:

- **Open the file directly:** double-click `index.html`, or open it from your browser with `Ctrl+O` / `Cmd+O`.
- **Serve it locally (recommended):** from the repository folder run

  ```bash
  python3 -m http.server 8000
  ```

  then open <http://localhost:8000> in your browser. Stop the server with `Ctrl+C`.
- **Use the hosted version:** open the live demo link above.

## Usage examples

1. Open the page. It loads the weather for Rome and the latest headlines automatically.
2. Type a city name in the search box, for example `Milano`, `London` or `New York`.
3. Press the **Cerca** button or hit `Enter`.
4. The weather card updates with the city name, current temperature in degrees Celsius, humidity as a percentage and wind speed in km/h.
5. Click any headline in the news card to open the full article in a new tab.

If the city is not found, the card shows the message `Città non trovata` (city not found) and keeps the previous values. If the headlines cannot be loaded, the news card shows `Notizie non disponibili` (news unavailable).

## Project structure

```text
weather-news-dashboard/
|-- index.html   # The whole app: markup, embedded CSS and JavaScript
`-- README.md
```

Inside `index.html`:

- the `<style>` block contains the glass-card layout, animations and responsive rules;
- the `<script>` block contains three functions: `searchCity()` for the search box, `loadWeather()` for the Open-Meteo geocoding and forecast requests, and `loadNews()` for the RSS headlines;
- the page calls `loadWeather('Roma')` and `loadNews()` as soon as it opens.

## Limits

- Current conditions only: there is no hourly or daily forecast, and no weather history.
- The search uses the first geocoding result, so a city name shared by several places may resolve to a different one than expected. Adding the country, for example `Cambridge, UK`, usually helps.
- Headlines come from a single fixed source (the ANSA RSS feed) and are fetched through the third-party `rss2json` conversion service. If that service or the feed is unavailable, the news card shows an error message.
- Data is loaded once when the page opens and when you search; there is no automatic refresh, so reload the page to get newer values.
- Nothing is saved: the last searched city is not remembered between visits, and there are no accounts or settings.
- An internet connection is required; offline, the page layout loads but the weather and news cards cannot fill in.
