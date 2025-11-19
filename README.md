# Global-EV-Sales-2010-2024-PowerBi-Dashboard

# Global Electric Vehicle Insights Dashboard (Based on IEA Global EV Data 2024)

This Power BI dashboard provides a comprehensive and interactive view of global Electric Vehicle (EV) trends using the **IEA Global EV Data 2024** dataset. The dashboard enables policymakers, analysts, business leaders, and sustainability teams to track EV adoption, sales, stock share, and market evolution across regions, powertrains, and vehicle modes.

---

## 🌍 Dataset 

**Source:** IEA Global EV Data 2024  
**File:** IEA Global EV Data 2024.csv  

### Key Fields in the Model

- **Region** – Country/market name (e.g., Australia, Austria, Belgium)
- **Category** – Historical or projected data
- **Parameter** – EV stock, EV sales, EV stock share, EV sales share, etc.
- **Mode** – Vehicle category (Cars, Buses, 2/3-wheelers, etc.)
- **Powertrain** – BEV, PHEV, EV
- **Year** – Time series (2010–2023+)
- **Unit** – Percent / Vehicles
- **Value** – Numeric value for the metric
- **Region_type** – Developed / Developing market classification
- **Registration** – *Custom column created to classify Old vs New registrations


This dataset allows complete analysis of global EV growth patterns: adoption rates, technology shifts, and regional market performance.

---

## 🌍 Overview

The dashboard is structured into **four analytical pages**:

1. **Regional & Category Trends**  
2. **Powertrain & Mode Insights**  
3. **Parameter & Unit Analysis**  
4. **Time Series & Comparative Analysis**

Together, they help users understand the global EV transition across markets, modes, and powertrains.

---

## 📊 Key Features by Dashboard Page

### 🔴 **1. Regional & Category Trends**
This section highlights how EV stock and value have grown across global regions.

Includes:
- **Total EV value over time** (2010–2035)  
- **EV value by region** (World, Europe, China, USA, India, etc.)  
- **Mode-wise region distribution** (Cars, Buses, Vans, Trucks, EV)  
- **Developed vs Developing region segmentation**  
- **Geospatial map of EV activity**  

**Key Insight:** EV value accelerates dramatically after 2020, reaching over **5.41bn** by 2035.

---

### 🔵 **2. Powertrain & Mode Insights**
This page analyzes the distribution and growth of EV powertrains worldwide.

Includes:
- Distribution of EV, BEV, PHEV, FCEV  
- Powertrain growth trends over time  
- EV type dominance by region (map visualization)  
- Share of modes (Cars, Buses, Vans, Trucks, EV)  
- Powertrain adoption across transport modes  

**Key Insight:**  
BEVs show the strongest global growth, with a sharp rise post-2020.

---

### 🟢 **3. Parameter & Unit Analysis**
This section evaluates the frequency, distribution, and value of recorded EV parameters globally.

Includes:
- Count of EV parameters by region  
- Most frequently recorded parameters (EV stock, EV sales, shares, charging points)  
- **Stock vs New Registrations (custom DAX column)**  
- YoY comparison of Old vs New registrations  
- Parameter trend by region  

**Key Insight:**  
EV stock and EV sales are the most documented parameters, with new registrations accelerating sharply after 2022.

---

### 🟣 **4. Time Series & Comparative Analysis**
Dedicated to forecasting and historical trend comparison.

Includes:
- Global year-wise EV stock trend (2010–2035)  
- BEV vs PHEV value trend comparison  
- Top region comparison (China vs Europe vs USA)  
- Cumulative EV value over the years  
- Region-wise EV peak year table  

**Key Insight:**  
2035 is the peak projected EV stock year for many regions including China, Europe, and India.

---

## 🧩 Data Model Enhancements

### **Custom Derived Columns**
- **Region_type** → Developed / Developing  
- **Registration** → *New Registration* or *Old Registration*  
  (Used heavily in Parameter Analysis page)

These enrich segmentation, filtering, and year-over-year comparisons.

---

## 🛠 Tech Stack

- **Power BI Desktop**
- **DAX** for measures and segmentation
- **Power Query (M)** for ETL
- **Star Schema Modeling**
- Custom slicers (Year-Year range slider)
- Map visualizations (Bing Maps)

---

## 📈 Business Applications

- Tracking EV adoption across global markets  
- Comparing BEV vs PHEV trends  
- Understanding policy-based EV registration patterns  
- Regional investment and sustainability planning  
- Forecasting long-term EV transitions  



---

## 📈 Insights Enabled

With this dashboard, users can:

- Assess global EV transition progress  
- Identify high-growth regions for EV adoption  
- Track BEV vs PHEV market evolution  
- Support decarbonization and mobility strategy decisions  

---




