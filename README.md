# 🌦️ SkyCast - Real-Time Weather Forecast

## Live Demo

**Live Website:** https://skycast-weather-9llwn8fwy-prayash-projects.vercel.app

**GitHub Repository:** https://github.com/prayash0909/Realtime-Weather-Forecast

SkyCast is a responsive weather forecasting web application built with React and Material UI. It uses the OpenWeatherMap API to provide real-time weather information for searched cities and the user's current location.

## ✨ Features

- Search weather by city name.
- Detect current location using browser geolocation.
- Display real-time temperature and weather conditions.
- Convert temperatures between Celsius and Fahrenheit.
- Dynamic weather icons based on weather conditions.
- 5-day weather forecast.
- Hourly weather forecast.
- Display humidity, wind speed, and feels-like temperature.
- Sunrise and sunset timings.
- Visibility and atmospheric pressure information.
- Air quality information.
- Search validation and error handling.
- Temperature-based color indicators.
- Winter-style background and snowflake icon at 0°C or below.
- Responsive design for desktop and mobile screens.
- Last updated timestamp.

## 📸 Screenshots

### Desktop Dashboard

![Desktop Dashboard](screenshots/desktop-dashboard.png)

### Weather Forecast

![Forecast Section](screenshots/forecast-section.png)

### Mobile Dashboard

![Mobile View](screenshots/mobile-view.png)

### Mobile Forecast

![Mobile Forecast](screenshots/mobile-forecast.png)

## 🛠️ Tech Stack

- React.js
- JavaScript
- Material UI (MUI)
- CSS3
- OpenWeatherMap API
- Vite

## 🚀 Getting Started

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/prayash0909/Realtime-Weather-Forecast.git
```

### 2. Navigate to the project directory

```bash
cd Realtime-Weather-Forecast
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure the API key

Create a `.env` file in the root directory and add your OpenWeatherMap API key:

```env
VITE_OPENWEATHER_API_KEY=your_api_key_here
```

Replace `your_api_key_here` with your actual API key.

**Note:** Never commit your actual API key to GitHub.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL displayed in your terminal to use the application.

## 🔑 API Information

Weather data is provided by the [OpenWeatherMap API](https://openweathermap.org/api).

You need your own API key to run this project locally.

## Project Structure

Realtime-Weather-Forecast/
├── public/
├── screenshots/
│ ├── desktop-dashboard.png
│ ├── forecast-section.png
│ ├── mobile-view.png
│ └── mobile-forecast.png
├── src/
│ ├── components/
│ │ ├── InfoBox.jsx
│ │ ├── Forecast.jsx
│ │ └── HourlyForecast.jsx
│ ├── WeatherApp.jsx
│ ├── App.css
│ └── index.css
├── .env.example
├── .gitignore
├── index.html
├── package.json
└── README.md

## 🧪 Testing and Validation

The project was checked using the following commands:

- `npm run lint` - Completed without reported ESLint errors.
- `npm run build` - Production build completed successfully.

The application was manually checked for:

- City weather search.
- Current location detection.
- Celsius and Fahrenheit conversion.
- Hourly and 5-day forecasts.
- Invalid city search handling.
- Responsive layout on desktop and mobile screens.

## ⚠️ Known Limitations

- An active OpenWeatherMap API key is required.
- Weather information depends on OpenWeatherMap API availability.
- The production build currently displays a large JavaScript bundle warning.

---

## 👨‍💻 Author

**Prayash Kumar Sabar**

- GitHub: [prayash0909](https://github.com/prayash0909)
- LinkedIn: [Prayash Kumar Sabar](https://www.linkedin.com/in/prayashkumarsabar/)
