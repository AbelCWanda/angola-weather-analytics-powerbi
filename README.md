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


## 📂 Repository Structure

```text
angola-weather-analytics-powerbi/
│
│
├── dashboard/
│   └── Angola_Weather_Dashboard.pbix
│
├── icons/
│   ├── daytime.png
│   ├── humidity.png
│   ├── location (2).png
│   ├── rain.png
│   ├── sunrise.png
│   ├── sunrise (1).png
│   ├── thermometer (1).png
│   ├── uv-index.png
│   ├── visibility.png 
│   ├── windy.png 
│   ├── witness.png 
│   └── sunset
│
├── images/
│   ├── background_angola_weather.png
│   ├── dashboard_angola_weather.png
│   ├── data_model_1.png
│   ├── data_model_2.png
│   ├── data_model_3.png
│   └── metrics_Angola_weather_api.png
├── License
└── README.md
```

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

## 🛡️ License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute this project with proper attribution.

---

# 👨‍💻 About the Author

## Abel Chimbua Wanda

**Telecommunications & Computer Networks Engineer**  
**Data Analytics | Business Intelligence | Data Engineering**

---

## 🎓 Microsoft Certifications

### 🏅 Earned Certifications

- 🔹 📊 **Microsoft Certified: Power BI Data Analyst Associate (PL-300)**
- 🔹 ☁️ **Microsoft Certified: Azure Data Fundamentals (DP-900)**
- 🔹 🏗️ **Microsoft Certified: Fabric Analytics Engineer Associate (DP-600)**
- 🔹 ⚙️ **Microsoft Certified: Fabric Data Engineer Associate (DP-700)**

<p align="left">
  🏆 4 Microsoft Certifications Earned
</p>

---

## 💡 Areas of Interest

- 📊 Data Analytics
- ⚙️ Data Engineering
- 🏗️ Data Science
- 📈 Business Intelligence
- 🗄️ Data Modeling
- 🔍 Analytics Engineering
- ☁️ Microsoft Fabric
- 🛢️ SQL Server(SSMS)
- 🛢️ Oracle Database
- 🚀 Modern Data Platforms

---

## 🛠️ Technical Skills

### Data & Analytics
- 📊 Power BI
- 📈 DAX
- 🔄 Power Query
- 🏗️ Data Modeling

### Data Engineering
- ⚙️ ETL / ELT
- 🗄️ SQL Server
- ☁️ Microsoft Fabric
- 🔗 Data Integration

### Programming & Databases
- 🐍 Python
- 🛢️ SQL
- 🏛️ Data Warehousing
- 📂 Data Architecture and Database Design
---

## 🤝 Connect With Me

https://www.linkedin.com/in/abel-chimbua-wanda-473922194/

https://github.com/AbelCWanda


---

⭐ If you found this project interesting, feel free to star the repository!
