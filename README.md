# 🌤️ Angola Weather Analytics | Power BI Dashboard


## 📌 Project Overview

An interactive weather analytics dashboard built with **Microsoft Power BI** and powered by **WeatherAPI**.

The project integrates weather data from multiple locations across Angola, transforming JSON API responses into meaningful visual insights.

It provides current weather conditions, daily forecasts, air quality indicators, and interactive location-based analysis.

## 📊 Dashboard Preview

<p align="center">
    <img src="images/dashboard_angola_weather.png" alt="Dashboard Angol Weather" width="900">
</p>

## ✨ Key Features

- 🌡️ Current temperature and weather conditions
- 📅 7-day weather forecast visualization
- 🌍 Interactive analysis across 12 Angolan locations
- 🌬️ Wind speed, humidity, pressure, and visibility
- 🌧️ Daily precipitation and rain probability
- 🌅 Sunrise and sunset information
- 🍃 Air quality monitoring (PM2.5, PM10, CO, NO₂, SO₂, O₃)
- 🎨 Dynamic KPI indicators using DAX

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Power BI | Interactive dashboards and visualization |
| WeatherAPI | Weather data extraction |
| Power Query (M) | JSON transformation and data preparation |
| DAX | Measures, KPIs, and conditional formatting |
| REST API | External data integration |

## 🗂️ Data Architecture

The data model is organized into the following tables:

| Table | Description |
|-------|-------------|
| `weather_report_01` to `weather_report_12` | Weather data retrieved for individual locations |
| `master_table` | Consolidated weather data across all locations |
| `current_data` | Current weather conditions |
| `forecast_day` | Daily weather forecast data |
| `forecast_hour` | Hourly weather forecast data |
| `Location` | Location dimension for interactive filtering |
| `metrics` | Supporting metrics and DAX calculations |

### Data Flow

**WeatherAPI → JSON Responses → Power Query → Data Model → DAX → Power BI Dashboard**

## 🚀 How It Was Built

### Step 1: Connect to WeatherAPI

- Created a WeatherAPI account.
- Generated an API key.
- Configured API requests for different Angolan locations.
- Retrieved weather data in JSON format.

Example API request:

```text
https://api.weatherapi.com/v1/forecast.json?key=YOUR_API_KEY&q=Luanda&days=7&aqi=yes
```

### Step 2: Transform Data with Power Query

- Connected Power BI to the REST API.
- Parsed nested JSON structures.
- Expanded weather and air quality records.
- Consolidated location-specific weather tables.
- Prepared current, daily, and hourly forecast datasets.

### Step 3: Build the Data Model

- Organized weather data into dedicated tables.
- Created a Location dimension.
- Configured relationships to support location-based filtering.

### Step 4: Create DAX Measures

Developed measures for:

- Temperature and weather KPIs
- Air quality indicators
- Rain probability analysis
- Dynamic colors and conditional formatting

### Step 5: Design the Dashboard

Built an interactive dashboard featuring:

- Weather overview cards
- Daily temperature trends
- Air quality visualization
- Rain probability charts
- Location selection and dynamic filtering

## 📍 Locations Covered

Luanda • Benguela • Huambo • Moxico

Namibe • Cabinda • Kuito • Uíge

Lubango • Caxito • Soyo • Catequero

## ▶️ How to Use

1. Download the `.pbix` file from the `dashboard` folder.
2. Open it in Power BI Desktop.
3. Configure your own WeatherAPI key in the data source settings.
4. Refresh the data.
5. Explore weather conditions across different locations.

> **Note:** An active WeatherAPI subscription and valid API key are required to refresh the data.

## 📚 References

- [WeatherAPI Documentation](https://www.weatherapi.com/docs/)
- [WeatherAPI Explorer](https://www.weatherapi.com/api-explorer#forecast)
- [Power BI Weather Dashboard Tutorial](https://thedeveloperyt.com/how-to-develop-a-power-bi-dashboard-with-weatherapi/)

## 👨‍💻 Author

**Abel C. Wanda**

Data Analytics | Business Intelligence | Data Engineering

---

⭐ If you found this project interesting, feel free to star the repository!
