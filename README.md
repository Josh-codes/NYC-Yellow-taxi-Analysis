# NYC Taxi Data Engineering & Analytics Pipeline

An end-to-end **data engineering and analytics project** built using the NYC Taxi Trip dataset.

The project demonstrates a complete workflow for extracting, transforming, validating, and analyzing large-scale taxi trip data using **Python, Mage, Google BigQuery, SQL, and Looker Studio**.

The final analytics layer processes and analyzes **130M+ NYC taxi trips from 2016**, with the goal of understanding taxi demand, revenue, trip behavior, payment patterns, and geographic activity across New York City.

---

## 📊 Dashboard

The final project includes a **3-page interactive Looker Studio dashboard**.

> 🔗 **Looker Studio Dashboard:** (https://datastudio.google.com/reporting/b7474a88-8e4e-4829-8498-5cbb1b353948)

### Page 1 — NYC Taxi Analytics

Provides a high-level overview of NYC taxi activity.

**KPIs**
- Total Trips
- Total Revenue
- Average Fare
- Average Trip Distance
- Average Trip Duration

**Visualizations**
- Monthly Taxi Demand & Revenue
- Taxi Demand by Hour
- Trips by Payment Type

#### Dashboard Preview

![NYC Taxi Analytics — Overview](dashboard/page1_overview.png)

---

### Page 2 — Trip & Revenue Analysis

Focuses on trip economics and customer behavior.

**KPIs**
- Average Fare
- Average Revenue per Mile
- Average Tip %

**Visualizations**
- Taxi Trips by Day of Week
- Revenue by Rate Code
- Trip Volume & Average Fare by Distance
- Average Tip % by Payment Type

#### Dashboard Preview

![Trip & Revenue Analysis](dashboard/page_2_trip_revenue.png)

---

### Page 3 — Geographic Analysis

Explores where taxi activity is concentrated across NYC.

**Visualizations**
- Trips with Valid Pickup Zone
- Top 10 Pickup Zones by Trips
- NYC Taxi Demand Map
- Revenue by Pickup Borough
- Top 10 Drop-off Zones by Trips

#### Dashboard Preview

![Geographic Analysis](dashboard/page_3_geographic.png)

---

# 🏗️ Architecture

```text
                    NYC Taxi Dataset
                           │
                           ▼
                  ┌─────────────────┐
                  │ Python Extraction│
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │      Mage       │
                  │ ETL Orchestration│
                  └────────┬────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
         Data Cleaning  Validation  Feature Engineering
              │            │            │
              └────────────┼────────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │    BigQuery     │
                  │ Data Warehouse  │
                  └────────┬────────┘
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
        Trip Analytics  Pickup Zones  Drop-off Zones
             │             │             │
             └─────────────┼─────────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │  Looker Studio  │
                  │    Dashboard    │
                  └─────────────────┘
```

---

##  Tech Stack

| Layer | Technology |
|---|---|
| Programming | Python |
| ETL / Orchestration | Mage |
| Data Warehouse | Google BigQuery |
| Data Transformation | SQL / Python |
| Data Analysis | SQL |
| Geographic Processing | BigQuery GEOGRAPHY |
| Visualization | Looker Studio |
| Cloud Platform | Google Cloud |
| Dataset | NYC Taxi Trip Data |

---

# 🔄 Data Pipeline

## 1. Data Extraction

The pipeline starts with NYC Taxi trip data containing millions of individual taxi records.

The dataset includes information such as:

- Pickup and drop-off timestamps
- Passenger count
- Trip distance
- Rate code
- Pickup location
- Drop-off location
- Payment type
- Fare amount
- Tip amount
- Tolls
- Taxes
- Total trip amount
- Vendor information

The extraction layer prepares the raw data for processing through the ETL pipeline.

---

## 2. ETL Orchestration with Mage

**Mage** is used to orchestrate the data engineering workflow.

The pipeline separates the ETL process into logical stages:

```text
Extract
   ↓
Transform
   ↓
Validate
   ↓
Load
```

The transformation layer performs data cleaning, feature engineering, and preparation of analytical fields before loading the data into BigQuery.

---

## 3. Data Cleaning

The raw taxi data contains a number of invalid and anomalous records.

Data quality checks were performed for:

- Negative fare amounts
- Negative total amounts
- Invalid passenger counts
- Zero or negative trip distances
- Invalid trip durations
- Extremely long trips
- Invalid timestamps
- Missing or invalid location IDs

The objective was to prevent anomalous records from distorting downstream KPIs and analysis.

---

## 4. Feature Engineering

Several derived features were created to support downstream analytics.

### Trip Features

```text
trip_duration_minutes
trip_distance
revenue_per_mile
tip_percentage
```

### Time Features

```text
pickup_year
pickup_month
pickup_month_name
pickup_date
pickup_hour
pickup_day_of_week
pickup_day_name
```

### Geographic Features

```text
pickup_location_id
dropoff_location_id
```

These transformations make the dataset easier to query and allow the dashboard to perform time-based, behavioral, and geographic analysis.

---

# ☁️ BigQuery Data Warehouse

The transformed data is loaded into **Google BigQuery** for analytical querying.

The main analytical dataset contains fields including:

```text
trip_id
vendor_id
pickup_datetime
dropoff_datetime
passenger_count
trip_distance

rate_code
payment_type

fare_amount
extra
mta_tax
tip_amount
tolls_amount
improvement_surcharge
total_amount

trip_duration_minutes
tip_percentage
revenue_per_mile

pickup_location_id
dropoff_location_id
```

BigQuery serves as the central analytical warehouse between the ETL pipeline and Looker Studio.

---

#  Geographic Data Modeling

To analyze taxi activity geographically, trip location IDs were enriched using NYC Taxi Zone reference data.

The project creates separate analytical datasets for pickup and drop-off locations.

### Pickup Zone Analytics

```text
zone_id
zone_name
borough
zone_geom
total_trips
total_revenue
avg_total_amount
avg_distance
avg_duration
avg_tip_percentage
```

### Drop-off Zone Analytics

The same analytical structure is created using the drop-off location.

The `zone_geom` field contains NYC taxi-zone boundaries using BigQuery's `GEOGRAPHY` data type.

This enables the Looker Studio dashboard to display a **filled NYC taxi-zone demand map** based on trip volume.

---

#  Dashboard Insights

The dashboard provides several insights into NYC taxi activity.

### 🚕 Overall Demand

The cleaned analytical dataset contains approximately:

> **130M+ taxi trips**

across the 2016 dataset.

### 💰 Revenue

Total revenue is approximately:

> **$2.1B**

with standard-rate trips accounting for the majority of revenue.

### ⏱️ Trip Characteristics

| Metric | Value |
|---|---:|
| Average Fare | $13.03 |
| Average Trip Distance | 4.67 miles |
| Average Trip Duration | 13.88 minutes |
| Average Revenue per Mile | $8.59 |
| Average Tip | 14.87% |

### 📅 Weekly Demand

Friday has the highest trip volume among the days of the week, while Monday has the lowest.

### 💳 Payment Behavior

Payment distribution is heavily concentrated around two payment methods:

| Payment Type | Share |
|---|---:|
| Credit Card | ~65.9% |
| Cash | ~33.6% |
| Other | <1% |

### 📍 Pickup Zones

The highest-volume pickup zones include:

1. Upper East Side South
2. Midtown Center
3. Upper East Side North
4. Penn Station / Madison Sq West
5. Midtown East

Taxi demand is heavily concentrated around Manhattan's major residential, commercial, and transportation areas.

### 🚉 Drop-off Zones

The highest-volume drop-off zones include:

1. Midtown Center
2. Upper East Side North
3. Upper East Side South
4. Murray Hill
5. Times Sq / Theatre District

The difference between pickup and drop-off rankings provides an interesting view of how taxi movement varies across NYC.

### 🏙️ Geographic Distribution

Manhattan dominates the dataset in terms of both taxi activity and revenue.

The geographic dashboard uses NYC taxi-zone boundaries to visualize the concentration of demand across the city.


---

# 📂 Project Structure

```text
nyc-taxi-data-engineering/
│
├── mage/
│   ├── data_loaders/
│   ├── transformers/
│   ├── data_exporters/
│   └── pipelines/
│
├── notebooks/
│   └── exploratory_analysis.ipynb
│
├── dashboard/
│   ├── page_1_overview.png
│   ├── page_2_trip_revenue.png
│   └── page_3_geographic.png
|
└── README.md
```
---

# 🎯 Business Questions

The project was designed to answer:

### Demand
- When is taxi demand highest?
- Which days have the most trips?
- How does demand vary throughout the day?
- Which months generate the most activity?

### Revenue
- How much revenue does the taxi network generate?
- Which rate codes contribute the most revenue?
- How does fare change with trip distance?
- What is the average revenue per mile?

### Customer Behavior
- Which payment methods are most common?
- How does tipping vary by payment type?
- How does trip distance relate to fare?

### Geography
- Which zones generate the most pickups?
- Which zones receive the most drop-offs?
- Which borough generates the most revenue?
- Where is taxi demand concentrated across NYC?

---
---


# 🔗 Links

**Looker Studio:**  
[View Interactive Dashboard](https://datastudio.google.com/reporting/b7474a88-8e4e-4829-8498-5cbb1b353948)

**Dataset:** NYC Taxi Trip Data

---

# 👨‍💻 Author

**Joshua**

AI & Data Science Engineering Student

**Interests:** Data Engineering · Data Analytics · Cloud Computing · Big Data · Analytics Engineering

---

⭐ If you found this project useful, feel free to explore the pipeline, SQL transformations, and dashboard implementation.
