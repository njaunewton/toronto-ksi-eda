# Toronto Severe Motor Vehicle Collisions (KSI) – Exploratory Data Analysis

## Project Overview

This project presents an Exploratory Data Analysis (EDA) of severe motor vehicle collisions in Toronto. The dataset includes records of collisions involving Killed or Seriously Injured (KSI) individuals.

The objective of this project was to explore patterns in person-level injury records, identify key distributions, and understand how injuries vary across time, location, road characteristics, and environmental conditions.

This project focuses strictly on exploratory analysis. No predictive modeling or causal inference was performed.

---

## Dataset

The dataset used in this project is:

**Motor Vehicle Collisions with KSI Data – 4326**  
Source: City of Toronto Open Data Portal

The dataset contains detailed records of individuals involved in severe collisions, including:

- Date and time of collision  
- Injury severity level  
- Road classification  
- Traffic control type  
- Light and road surface conditions  
- Location characteristics  
- Behaviour-related variables  

The raw dataset is stored in:

Data/raw/

---

## Project Structure

EDA_OpenData/
│
├── Data/
│   ├── raw/
│   │   └── Motor Vehicle Collisions with KSI Data - 4326.csv
│   │
│   └── processed/
│       ├── toronto_ksi_person_level.csv
│       └── toronto_ksi_collision_level.csv
│
├── notebooks/
│   └── toronto_ksi_eda.ipynb
│
├── reports/
│   ├── toronto_ksi_eda_html.html
│   └── toronto_ksi_eda_PDF.pdf
│
└── README.md

---

## Data Preparation

The dataset was cleaned and structured before analysis:

- Converted DATE column to datetime format  
- Extracted YEAR, MONTH, and HOUR features  
- Reviewed missing values  
- Checked for duplicates  
- Created both person-level and collision-level datasets  
- Preserved the original raw dataset  

The primary analysis was conducted using the person-level dataset to better reflect human impact rather than only counting collisions.

---

## Exploratory Analysis

The exploratory analysis examined:

- Distribution of injury severity levels  
- Person-level records over time  
- Time-of-day patterns  
- Collision location types  
- Road surface conditions (RDSFCOND)  
- Traffic control types  
- Road classifications  
- Selected behavioural factors  

The goal was to identify patterns and distributions, not to draw causal conclusions.

---

## Tools and Libraries

The analysis was performed in Python using:

- pandas  
- numpy  
- matplotlib  
- seaborn  
- Jupyter Notebook  

---

## Key Notes

- This project is strictly Exploratory Data Analysis (EDA).  
- No predictive models were developed.  
- No policy recommendations were made.  
- Findings represent descriptive patterns within the dataset.  

---

## AUTHOR

Newton Mirang'a
North American College of Information Technology (NACIT)  
Capstone Project – Recommendation Systems
