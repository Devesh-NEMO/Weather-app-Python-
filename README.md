# Weather App

A desktop weather application built with Python and PyQt5 that fetches real-time weather data from the OpenWeatherMap API.

## Features

- Search weather by city name
- Displays temperature in Celsius
- Shows weather condition with emoji
- Shows weather description
- Error handling for invalid cities, API errors, and network issues

## Libraries Used

| Library | Purpose |
|---------|---------|
| **PyQt5** | GUI framework for the desktop interface |
| **requests** | HTTP client for API calls to OpenWeatherMap |

## Prerequisites

- Python 3.13+
- OpenWeatherMap API key (included)

## Installation

1. Clone or download the project
2. Create a virtual environment (optional but recommended):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. Install dependencies:
   ```bash
   pip install PyQt5 requests
   ```

## Usage

Run the application:
```bash
python main.py
```

Type a city name in the input field and click **Get Weather**.

## Weather Emoji Reference

| Weather Code | Condition | Emoji |
|-------------|-----------|-------|
| 200–232 | Thunderstorm | ⛈️ |
| 300–321 | Drizzle | 🌦️ |
| 500–531 | Rain | 🌧️ |
| 600–622 | Snow | ❄️ |
| 700–741 | Atmosphere (fog, mist) | 🌫️ |
| 762 | Volcanic ash | 🌋 |
| 771 | Squalls | 💨 |
| 781 | Tornado | 🌪️ |
| 800 | Clear sky | ☀️ |
| 801–804 | Clouds | ☁️ |

## API

This app uses the [OpenWeatherMap Current Weather Data](https://openweathermap.org/current) API.
