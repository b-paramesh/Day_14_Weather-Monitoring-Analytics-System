Here is a **clean, professional, GitHub-friendly README.md** — properly formatted, concise, and polished specifically for a **GitHub project**.

You can **copy–paste directly** into your repository.

---

# 🌦️ Weather Monitoring & Analytics System

*A Real-Time Weather ETL Pipeline using Python, Open-Meteo API & Supabase*

---

## 📌 Overview

This project automates the **extraction, transformation, loading, and analysis** of real-time weather data.
It fetches hourly weather metrics, cleans and structures the data, loads it into a Supabase cloud database, and finally generates analytics and visual insights.

This project was developed as part of the **TekWorks 300-Hour AIDS Training Program (Day 14)**.

---

## 🧱 Features

### ✔ **1. Extract – Open-Meteo API**

* Fetches real-time weather data for multiple cities
* Captures:

  * Temperature (°C)
  * Humidity (%)
  * Wind Speed (km/h)
  * Feels-Like Index
* Saves raw JSON responses → `data/raw/`
* Includes:

  * Retry logic
  * Error handling
  * Timestamped filenames

---

### ✔ **2. Transform – Clean & Engineer Features**

Transforms raw weather data into a machine-learning-ready CSV.

Includes:

* Timestamp standardization
* Numeric conversion
* Missing value handling
* Engineered features:

  * **Temperature Category** (Cold / Warm / Hot)
  * **Feels-Like Temperature**
  * **Hour-of-Day Feature**
* Output saved → `data/staged/weather_transformed.csv`

---

### ✔ **3. Load – Supabase Cloud Database**

Uploads processed data into the Supabase table: **`weather_data`**

Features:

* Batch inserts
* NaN → NULL conversions
* JSON-safe cleaning
* ISO formatted timestamps

---

### ✔ **4. Analysis – Insights & Visualization**

Generates analytical reports such as:

* Temperature trends
* Humidity and wind-speed patterns
* City-wise weather comparison charts

Outputs saved to → `data/processed/`

---

## 📁 Project Structure

```
Weather-Monitoring-Analytics-System/
│
├── extract.py
├── transform.py
├── load.py
├── etl_analysis.py
├── run_pipeline.py
│
├── data/
│   ├── raw/
│   ├── staged/
│   ├── processed/
│
└── README.md
```

---

## 🚀 Run the Full ETL Pipeline

To execute **all steps (Extract → Transform → Load → Analyze)**:

```bash
python run_pipeline.py
```

Or run manually:

```bash
python extract.py
python transform.py
python load.py
python etl_analysis.py
```

---

## 🔧 Tech Stack

* **Python 3.10+**
* **Open-Meteo Weather API**
* **Pandas**
* **Supabase (PostgreSQL)**
* **Matplotlib / Seaborn**
* **dotenv**

---

## 🌍 API Used

**Open-Meteo Weather API**
[https://open-meteo.com/en/docs](https://open-meteo.com/en/docs)

---

## 🙌 Acknowledgement

Developed under the mentorship of **Karunakar Eede Sir**
as part of **TekWorks – Advanced AIDS Program (300 Hours)**.

---

## ⭐ GitHub Repository

[https://github.com/b-paramesh/Day_14_Weather-Monitoring-Analytics-System](https://github.com/b-paramesh/Day_14_Weather-Monitoring-Analytics-System)
