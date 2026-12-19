# Health Inequity in India: Maternal & Child Health Intelligence Dashboard

Analytics internship project at **Piramal Foundation** examining maternal and child care gaps across **36 Indian states and UTs**, using 136K+ household survey records.

![Dashboard preview](images/dashboard_preview.png)

## The Question
Hospital births are up, but child anemia is still high. **Where does care break down?**

## Custom Metric
**Care Drop-off Gap = Institutional Delivery % − ANC 4+ Coverage %**

| KPI | Value |
|---|---|
| Avg institutional delivery | 87.06% |
| Avg ANC 4+ coverage | 67.95% |
| Avg care drop-off gap | 19.11 pts |

## Key Findings
- Mothers reach hospitals to deliver, but many skip full antenatal care (4+ visits).
- **Widest gaps:** Nagaland (61.6), Bihar (52.8), Uttar Pradesh (52.7).
- **Top 5 priority states** (Jharkhand, Arunachal Pradesh, Uttar Pradesh, Bihar, Nagaland) all fall in the *Critical* tier (gap of 40+ points).
- **Anemia paradox:** Nagaland and Arunachal Pradesh have sanitation coverage of 95%+ yet child anemia of 80%+.

## Recommendations
1. **Care drop-off gap:** shift ASHA/ANM incentives from delivery escorts to tracking all 4 ANC visits.
2. **Child anemia paradox:** pair sanitation with iron-folic acid supplements and dietary support.
3. **Priority states:** start with mobile prenatal diagnostic camps and digital trimester alerts.

## Workflow
136K+ household rows → 36 state-level records

| Tool | Role |
|---|---|
| **Python** | Clean and engineer: smart column finder for varying survey column names, state code mapping (numeric codes → 36 state/UT names), binary flags (toilet, ANC 4+, anemia), state-level summary, drop-off gap |
| **MySQL** | Store and audit: primary-key table, national averages, top-5 ranking, risk tiers |
| **Power BI** | Visualize: KPI cards, state comparison, scatter plot, priority table, state filter |

```python
anc4 = 1 if visits >= 4 else 0      # ANC 4+ flag
toilet = 0 if none else 1           # Sanitation flag
gap = delivery - anc4               # Care drop-off gap (at state level, in % points)
```

## Repository Structure
```
├── dashboard/
│   └── Piramal_Foundation_Dashboard.pbix   # Power BI report (open in Power BI Desktop)
├── presentation/
│   └── Piramal_Health_Analytics.pptx       # Project summary deck
├── images/
│   ├── dashboard_preview.png
│   └── piramal_foundation_logo.png
└── README.md
```

## How to Use
Download `dashboard/Piramal_Foundation_Dashboard.pbix` and open it in Power BI Desktop. The report was built against a MySQL database, so refreshing data requires your own connection.

## Author
**Akshat Rana**, Analytics Intern, Piramal Foundation
