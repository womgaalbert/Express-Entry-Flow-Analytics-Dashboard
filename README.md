# 📊 Express Entry Analytics Dashboard  
### CM AVOCATS – Immigration Data Intelligence Project

---

## 🔎 Project Overview

This project develops an **interactive immigration analytics dashboard** focused on analyzing:

- Express Entry pool extractions (Invitations to Apply – ITA)
- CRS score trends
- Pool distribution by score ranges
- Effective permanent resident admissions
- Conversion rates (Pool → ITA → Admission)

The objective is to transform official immigration statistics into:

- Strategic insights for clients  
- Predictive analytics  
- Decision-support dashboards  
- High-value analytical services  

This initiative positions **CM AVOCATS** as a data-driven immigration law firm.

---

## 🎯 Project Objectives

- Track Express Entry draw trends  
- Analyze CRS cut-off evolution  
- Measure selection and admission conversion rates  
- Model scenario simulations for clients  
- Build interactive dashboards in Power BI  
- Deploy an accessible analytics interface  

---

## 🏛 Official Data Sources (Government Only)

This project relies strictly on official Canadian government data.

### 1️⃣ Immigration, Refugees and Citizenship Canada (IRCC)

- Express Entry Year-End Reports  
  https://www.canada.ca/en/immigration-refugees-citizenship/corporate/publications-manuals.html

- Express Entry Rounds of Invitations  
  https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/rounds-invitations.html

- IRCC Open Data Portal  
  https://search.open.canada.ca/data/?owner_org=cic

---

### 2️⃣ Open Government Canada

- Express Entry Invited Candidates Dataset  
- Permanent Resident Admissions Dataset  

https://open.canada.ca/

---

## 📈 Key Performance Indicators (KPIs)

The dashboard will compute and visualize:

- Total Profiles Submitted  
- Active Pool Size  
- ITAs Issued (per year, per category)  
- CRS Minimum Score per Draw  
- Pool Score Distribution  
- Admission Count (Permanent Residents)  
- Selection Rate = ITA / Pool Size  
- Admission Conversion Rate = Admissions / ITA  
- Time Lag Between ITA and Admission  
- Provincial Destination Distribution  

---

## 🛠 Technology Stack

### 🐍 Data Processing
- Python 3.x  
- Pandas  
- NumPy  
- Requests  
- Matplotlib / Seaborn  

### 📊 Business Intelligence
- Power BI Desktop  
- Power BI Service  

### 🚀 Deployment
- GitHub repository  
- Power BI Cloud publication  
- Optional embedded dashboard for client portal  

---

## 📂 Project Structure
```
express-entry-analytics/
│
├── data/
│   ├── raw/                      # Original downloaded datasets
│   └── cleaned/                  # Processed datasets
│
├── notebooks/
│   ├── data_cleaning.ipynb
│   └── exploratory_analysis.ipynb
│
├── scripts/
│   ├── data_extraction.py
│   ├── data_cleaning.py
│   └── kpi_calculations.py
│
├── powerbi/
│   └── ExpressEntryDashboard.pbix
│
├── reports/
│   └── quarterly_report_template.pdf
│
└── README.md
```

