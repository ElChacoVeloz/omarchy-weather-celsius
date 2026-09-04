# Omarchy Weather (Celsius)

A Celsius-only fork of the Omarchy weather bar widget, with the current
temperature shown right next to the condition icon in the bar.

## Features

- Always reports temperatures in Celsius — no Fahrenheit fallback,
  regardless of locale, country, or wttr.in's own detection
- Shows the current temperature next to the weather icon in the bar, not
  just in the detail popup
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
