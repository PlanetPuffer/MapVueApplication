# MapVueApplication

A Vue 2 web app for searching places on a Google Map and seeing the time zone and local time at each one.

![Demonstration](Demonstration.png)

## What it does

- Shows an interactive Google Map.
- Searches for a place with the Google Maps Geocoder (press Enter or click Search), drops a pin and centres the map on it.
- Marks your current location using the browser's Geolocation API.
- Looks up the time zone for each pin with the Google Time Zone API (via Axios) and lists the place, coordinates, time zone and local time in a data table.
- Lets you select rows and delete them, which also removes their pins from the map.
- Alerts the user when a location, geocode or time zone request fails.

## Tech stack

- Vue 2 and Vuetify 2
- Vue CLI 5 (webpack)
- Axios
- Google Maps JavaScript API (with Places), Geocoding and Time Zone APIs

## Running it

You need Node.js and a Google Maps API key with the Maps JavaScript, Geocoding and Time Zone APIs enabled.

```
npm install
cp .env.example .env
# edit .env and set VUE_APP_GOOGLE_MAPS_API_KEY
npm run serve
```

The terminal prints the local address. Other scripts:

```
npm run build   # production build into dist/
npm run lint
```

### Configuration

| Variable | Purpose |
|---|---|
| `VUE_APP_GOOGLE_MAPS_API_KEY` | Google Maps API key, injected at build time into the Maps script tag and the Time Zone request |

`.env` is gitignored. Because the key is embedded in the built site, restrict it by HTTP referrer and by API in Google Cloud Console.

## Project structure

```
public/index.html   loads the Google Maps script
src/App.vue         map, search, table and time zone logic
src/plugins/        Vuetify setup
```
