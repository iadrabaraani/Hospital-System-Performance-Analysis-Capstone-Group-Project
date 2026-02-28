# Hospital System Performance Analysis

## Overview
This Power BI project analyzes the performance of *5,384 hospitals across the United States* to identify key drivers of quality ratings and performance gaps. The dashboard enables comparison across states, hospital types, and ownership models using structured BI methodology.

---

## Executive Summary
- *Average Overall Rating:* 3.14 / 5  
- *High-Performing Hospitals (≥4 rating):* 14%  
- *Emergency Services Availability:* 83%  
- *Birthing Friendly Hospitals:* ~41%  
- *Primary Performance Gap:* Readmissions  
- *Key Insight:* Significant geographic disparities across states  

---

## Key Analysis Areas
- *Geographic Performance:*  
  Top-performing states include Utah and South Dakota, while regions such as Puerto Rico and the Virgin Islands rank lowest.

- *Ownership & Hospital Type:*  
  Voluntary non-profit hospitals dominate the dataset and generally show slightly stronger performance. VA hospitals outperform standard acute care facilities on average.

- *Quality Measures Deep Dive:*  
  Mortality, Readmission, and Safety measures were analyzed.  
  Readmissions show the highest concentration of “Worse” metrics, significantly impacting overall ratings.

- *Adjusted Rating Model:*  
  A custom Adjusted Rating was created to normalize performance and enable fair benchmarking across states.

---

## Dashboard Features
- Interactive filters (State, Hospital Type, Ownership, Rating Range)
- KPI cards and performance benchmarking
- What-If parameter for threshold simulation
- Geographic performance visualization
- Quality Index and State Ranking model

---

## Data & Model
- *Source:* Hospital_General_Information.csv  
- *Rows:* 5,384  
- *Model Type:* Star Schema (Fact + Dimension tables)  
- *Tools Used:* Power BI, DAX, Power Query  

---

## Business Recommendations
- Strengthen post-discharge follow-up to reduce readmissions  
- Benchmark high-performing states  
- Expand maternal safety initiatives  
- Adopt best practices from high-performing governance models (e.g., VA system)  

---

## Project Objective
To build a scalable, data-driven hospital performance dashboard that supports healthcare quality improvement and strategic decision-making.

---

### Team – Group 2
Inaara Bardai  
Rudreshkumar Chovatiya  
Sandip Das  
Sachin Koulgi
