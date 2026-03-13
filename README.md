
<div align="center">

# 🏥 Provider Referral Command Center

### *Healthcare Analytics Dashboard | Power BI | 600+ Referrals | Real-Time Provider Intelligence*

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=power-bi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Advanced-1f6feb?style=for-the-badge)](https://docs.microsoft.com/en-us/dax/)
[![Healthcare](https://img.shields.io/badge/Healthcare-Data%20Analytics-2ea44f?style=for-the-badge)](https://www.cms.gov/)

**⭐ Star Schema | 12 Advanced DAX Measures | 3-Page Executive Suite ⭐**

</div>

---

## 🎯 What Makes This Special

> **"Turned raw referral logs into a command center that shows executives exactly where their providers are overwhelmed and where opportunities hide."**

**Impact Metrics:**
- 📊 **600+ referral records** analyzed across 4 markets  
- 👨‍⚕️ **50 provider profiles** with specialty drill-downs  
- 🏥 **20 diagnosis categories** mapped to ICD-10 codes  
- 📈 **12 production DAX measures** powering real-time KPIs  
- 🎨 **Custom JSON theme** for executive-grade presentation  

---

## 🖼️ Dashboard Preview

<div align="center">

| Executive Dashboard | Provider Analysis | Clinical Insights |
|:-------------------:|:-----------------:|:-----------------:|
| <img src="report_exports/Executive_Dashboard.png" width="350"/> | <img src="report_exports/Provider_Analysis.png" width="350"/> | <img src="report_exports/Clinical_&_Target_Insights.png" width="350"/> |

</div>


---

## 🏗️ Architecture That Scales

```text
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Executive   │  │   Provider   │  │   Clinical   │      │
│  │  Dashboard   │  │   Analysis   │  │   Insights   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                           │
                    ┌──────┴──────┐
                    │  DAX Engine │
                    │  12 Measures│
                    └──────┬──────┘
                           │
┌─────────────────────────────────────────────────────────────┐
│                     DATA MODEL (Star Schema)                │
│                                                             │
│   ┌──────────┐    ┌──────────┐    ┌──────────────┐         │
│   │ Referrals│────│ Providers│    │ ICD10_Codes  │         │
│   │  (Fact)  │    │(Dim)     │    │(Dim)         │         │
│   └─────┬────┘    └──────────┘    └──────────────┘         │
│         │                                                  │
│   ┌─────┴────┐    ┌──────────┐                            │
│   │ Monthly  │────│   Date   │                            │
│   │ Targets  │    │(Dim)     │                            │
│   └──────────┘    └──────────┘                            │
└─────────────────────────────────────────────────────────────┘
```


---

## 🎓 Technical Deep Dive

### **Data Modeling**

- **Star Schema Design:** 5-table dimensional model optimized for analytical queries
- **Relationship Architecture:** 1:N and N:M relationships with bidirectional filtering where appropriate
- **Data Quality:** Referential integrity across 600+ transactions, 50 providers, 20 diagnoses


### **Advanced DAX Calculations**

```dax
-- Time Intelligence with Error Handling
MoM_Change = 
VAR CurrentMonth = [Total Referrals]
VAR PreviousMonth = CALCULATE(
    [Total Referrals],
    DATEADD('Date'[Date], -1, MONTH)
)
RETURN DIVIDE(CurrentMonth - PreviousMonth, PreviousMonth, 0)

-- Dynamic Ranking with Context
Provider Rank = 
RANKX(
    ALLSELECTED(Referrals[Provider_Name]),
    [Total Referrals],
    ,
    DESC,
    Dense
)
```

**Measure Categories:**

- ✅ **KPIs:** Total Referrals, Active Providers, Avg per Provider
- ✅ **Time Intelligence:** MoM Change, YTD Referrals
- ✅ **Provider Analytics:** Top Provider Referrals, Provider Rank
- ✅ **Clinical Insights:** Referrals by Category, Top Diagnosis Count
- ✅ **Target Tracking:** Target Achievement %, Variance to Target


### **Visual Engineering**

- **Conditional Formatting:** Gradient heat maps showing provider workload intensity
- **Dynamic Filtering:** Cross-page slicer synchronization (Market, Specialty, Date)
- **Top-N Analysis:** Automatic highlighting of top 10 performers
- **Custom Theme:** JSON-controlled typography, color palette, KPI styling

---

## 📂 What’s Inside

```text
Provider_Referral_Command_Center_/
│
├── 📖 README.md                      # You're here – overview, story, and screenshots
├── 📄 data_sources.md                # Data source note + dictionary
├── 🎨 ProviderReferralTheme.json     # Custom visual theme (JSON)
├── 📐 DAX_Measures.dax               # All 12 measures (copy/paste ready)
│
├── 📁 powerbi/                       # Power BI project artifacts (PBIP-ready)
│   └── (PBIP project files, if saved as project)
│
└── 📁 report_exports/                # Viewer-friendly outputs
    └── Provider_Referral_Command_Center.pdf
```

> Note: The original Excel data file is not included in this repository due to size and privacy considerations. In practice, you would place `Referral_Data_v2.xlsx` in a local `data/raw/` folder and point Power BI to that location.

---

## 🚀 Quick Start (For Reviewers)

You don’t need the data to get value from this repo:

1. **Skim the README** for the problem, architecture, and key insights.
2. Open `report_exports/Provider_Referral_Command_Center.pdf` to see the full dashboard layout.
3. Review `DAX_Measures.dax` for core business logic and calculations.
4. Inspect `ProviderReferralTheme.json` to see how the visual standards are defined.

When used as a live project with data:

```bash
# 1. Clone this repository
git clone https://github.com/yourusername/provider-referral-command-center-.git

# 2. Open the PBIX/PBIP locally (not tracked in GitHub)
# Power BI Desktop → Open local file

# 3. Point to your local data source
# Data source settings → Change source → data/raw/Referral_Data_v2.xlsx

# 4. Refresh and explore all three pages
```


---

## 💡 Key Insights This Dashboard Reveals

| Question | Where to Find It |
| :-- | :-- |
| *“Which providers are overloaded?”* | Provider Analysis → Heat Map (darker = busier) |
| *“What diagnoses are trending?”* | Clinical Insights → Top Diagnosis bar chart |
| *“Are we hitting monthly targets?”* | Clinical Insights → Target Achievement visuals |
| *“Which market is growing fastest?”* | Executive Dashboard → Monthly trend lines |
| *“Who are our top 10 performers?”* | Executive Dashboard → Provider ranking table |


---

## 🏆 Why This Stands Out

**For Data Engineers:**

- Production-style star schema with dimensional modeling
- Advanced DAX patterns (VAR, CALCULATE, USERELATIONSHIP, RANKX)
- Relationship handling that supports flexible analysis without ambiguity

**For Analysts:**

- Executive-ready visualizations with clear, uncluttered layouts
- Interactive filtering that works across pages and segments
- Conditional formatting that surfaces stories, not just colors

**For Healthcare Stakeholders:**

- Provider workload visibility to help prevent burnout
- Diagnosis pattern tracking for better resource allocation
- Target achievement monitoring to keep operations on track

---

## 📈 Skills Demonstrated

- ✅ **Data Modeling:** Star schema, dimensional design, relationship optimization
- ✅ **DAX Programming:** Complex measures, time intelligence, dynamic ranking
- ✅ **Visualization:** Executive dashboards, heat maps, conditional formatting
- ✅ **UX/UI:** Custom themes, intuitive filtering, cross-page navigation
- ✅ **Documentation:** Technical writing, data source documentation, GitHub presentation

---

## 🔍 Common README Mistakes I Avoided

- ❌ Vague one-liner like “Analysis of sales data” with no context
- ❌ No explanation of the problem, data, or results
- ❌ No visuals or preview of the dashboard
- ❌ Missing instructions on how to explore or run the project
- ❌ No data source explanation or privacy note

This README clearly states the problem, data, methods, results, and how to explore, which is what hiring managers expect from strong data portfolios. [web:252][web:265][web:266]

---

<div align="center">

**Built with Power BI Desktop | 5-Table Star Schema | 12 Advanced Measures | 3 Executive Pages**

*Ready to turn healthcare referral data into command-center intelligence.*

[🌟 Star this repo](#) · [🐛 Report issues](#) · [💼 Connect on LinkedIn](#)

</div>


<div align="center">⁂</div>
