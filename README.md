# Omarchy Weather (Celsius)

A Celsius-only fork of the Omarchy weather bar widget, with the current
temperature shown right next to the condition icon in the bar and an
hourly forecast for the next 5 hours in the detail panel.

## Features

- Always reports temperatures in Celsius — no Fahrenheit fallback,
  regardless of locale, country, or wttr.in's own detection
- Shows the current temperature next to the weather icon in the bar, not
  just in the detail popup
- Hourly forecast for the next 5 hours in the panel: hour, day/night-aware
  condition icon, and temperature (Open-Meteo data)
- Everything else from the stock Weather widget: location search, 3-day
  forecast, feels-like/wind/humidity, right-click to notify, middle-click
  to refresh

## Installation

```
omarchy plugin add https://github.com/ElChacoVeloz/omarchy-weather-celsius.git --enable
```

## Troubleshooting

If the widget doesn't show up in the bar, it usually has no weather data
yet. With no saved location, the plugin detects your location from your IP
address via wttr.in, and when wttr.in is down the widget stays hidden. Save
a location with coordinates so the plugin can go straight to Open-Meteo:

```
omarchy-weather-location --set "Houston, TX" 29.77,-95.60
```

Or click the location name in the panel and search for your city.

Changes to the plugin's files reload its code, but the widget already in
the bar isn't rebuilt; run `omarchy restart shell` to see them.

## Remove

```
omarchy plugin remove iserrano.weather --yes
```

## Changelog

### 2.0.2

- Fixed: when the shell started before the network was up (e.g. at boot
  or waking from suspend), the three quick retries ran out and the widget
  stayed hidden until the next 15-minute refresh. While there is no
  weather data yet, requests now keep retrying with backoff (2.5 s,
  doubling up to every 60 s)

### 2.0.1

- Fixed: Open-Meteo forecast requests failed with HTTP 403, leaving the
  widget hidden. Requests now send the system timezone (read with
  `timedatectl`) instead of `timezone=auto`, falling back to `auto` if
  it can't be read

### 2.0.0

- New: hourly forecast row for the next 5 hours (strictly upcoming hours,
  day/night-aware icons), placed between current conditions and the 3-day
  forecast
- Fixed: panel no longer breaks on current Omarchy shells — uses the new
  `setCenterHoverRevealSuppressed()` bar API when available (the property
  became read-only upstream), with a fallback for older shells
- Fixed: restored country matching in `countryUsesImperial` (typo made
  "US"/"USA" never match; harmless in this Celsius-only fork but kept
  correct for the shared model code)

### 1.1.0

- Celsius-only fork with the bar temperature pill
