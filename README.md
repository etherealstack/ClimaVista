Welcome to the **ClimaVista**! This directory contains the source code, assets, and necessary resources for the Weather Application built during the **CodingWallah Web Development Series**. 

This project demonstrates how to build a dynamic, full-stack web application from scratch that fetches and displays real-time weather data using a public API.

## 🚀 Features

* **Real-time Weather Data:** Fetches live weather conditions (temperature, humidity, wind speed, etc.) using a third-party weather API.
* **Dynamic User Interface:** A clean, responsive front-end built with HTML and CSS that updates dynamically based on the weather conditions.
* **Search Functionality:** Users can search for current weather conditions by city name.
* **Server-Side Rendering:** Uses Java JSP and Servlets to securely handle client requests and process API responses before sending them to the frontend.

## 🛠️ Tech Stack

**Frontend:**
* HTML5
* CSS3
* JavaScript (Vanilla)

**Backend:**
* Java
* JSP (JavaServer Pages)
* Servlets

**Tools & APIs:**
* [OpenWeatherMap API](https://openweathermap.org/api) (or similar public weather API)
* Apache Tomcat Server (for running JSP/Servlets)
* IDE: VS Code / Eclipse / IntelliJ IDEA

## 📂 Folder Structure

*(Note: Adjust this structure based on the exact files in your repository)*
```text
WeatherProjectResources/
│
├── src/
│   ├── main/java/          # Java Servlet classes
│   └── webapp/             # Web resources
│       ├── index.jsp       # Main landing page
│       ├── css/            # Stylesheets
│       ├── js/             # JavaScript files (API fetching/DOM manipulation)
│       └── images/         # Weather icons and background assets
│
└── lib/                    # Required Java dependencies (.jar files)
