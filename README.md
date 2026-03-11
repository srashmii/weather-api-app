# Weather App

A simple Django app that shows real-time weather for two cities using the OpenWeatherMap API.

---

## What it does

- Compare current weather for two cities on one page.
- Shows temperature (°C), humidity, wind speed, and conditions.
- Uses OpenWeatherMap for live data. Handles invalid city names.

---

## Requirements

- Python 3.x
- `requests`, `Django`

```bash
pip install requests Django
```

---

## Setup

1. **Clone**

   ```bash
   git clone https://github.com/srashmii/weather-api-app.git
   cd weather-api-app
   ```

2. **OpenWeatherMap API key**

   - Sign up at [OpenWeatherMap](https://openweathermap.org/) and get an API key.
   - Create a file named `API_KEY` in the project root and paste the key (nothing else).

3. **Run**

   ```bash
   python manage.py runserver
   ```

   Open the app in your browser, enter two city names, and click **Compare Weather**.

---

## License

MIT. See `LICENSE`.
