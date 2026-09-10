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

## Remove

```
omarchy plugin remove iserrano.weather --yes
```

## Changelog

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
