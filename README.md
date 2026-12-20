# Developer Tech Trends & Demographics (2024 Survey Analysis)

**Author:** Ravi Das Gupta  
**GitHub:** [ravigupta1729](https://github.com/ravigupta1729)  
**Context:** IBM Data Analyst Capstone Project (IBM-DA0321EN) — Stack Overflow 2024 Developer Survey & Market Data

## Live & Archival Deliverables

* **Google Looker Studio (Interactive View):** [Open Tech_Survey_Dashboard](https://datastudio.google.com/s/vnVgAu4ahwk)
* **Looker Studio Export (PDF):** [dashboards/Looker_Studio_Tech_Survey_Dashboard.pdf](dashboards/Looker_Studio_Tech_Survey_Dashboard.pdf)
* **IBM Cognos Analytics Export (PDF):** [dashboards/Cognos_Tech_Survey_Dashboard.pdf](dashboards/Cognos_Tech_Survey_Dashboard.pdf)
* **Capstone Report (PDF):** [reports/Developer_Tech_Trends_2024_Capstone_Report.pdf](reports/Developer_Tech_Trends_2024_Capstone_Report.pdf)
* **Capstone Report (Editable PPTX):** [reports/Developer_Tech_Trends_2024_Capstone_Report.pptx](reports/Developer_Tech_Trends_2024_Capstone_Report.pptx)
* **Cleaned Google Colab Notebook:** [notebooks/IBM_Data_Analyst_Capstone_Project.ipynb](notebooks/IBM_Data_Analyst_Capstone_Project.ipynb)

## Headline Metrics

| Metric | Value | Notes |
| :--- | :--- | :--- |
| API Job Postings | 27,005 | Module 1 JSON extraction (`job-postings.xlsx`) |
| Scraped Language Salaries | 10 | Module 1 HTML table (`popular-languages.csv`), top: Swift ($130,801) |
| Deduplicated Survey Rows | 65,437 | Removed 20 exact duplicates from 65,457 rows |
| Valid BI Cohort | 18,845 | Distinct respondents (`COUNT_DISTINCT(ResponseId)`) |
| PostgreSQL Intent Growth | +27.3% | 994 worked with -> 1,265 desired next year |

## Repository Organization

```text
Developer_Tech_Trends_2024/
├── README.md
├── .gitignore
├── assets/
│   ├── looker_tab_1.png ... looker_tab_3.png
│   ├── cognos_page_1.png ... cognos_page_4.png
│   └── colab_*.png
├── dashboards/
│   ├── Looker_Studio_Tech_Survey_Dashboard.pdf
│   └── Cognos_Tech_Survey_Dashboard.pdf
├── notebooks/
│   └── IBM_Data_Analyst_Capstone_Project.ipynb
└── reports/
    ├── Developer_Tech_Trends_2024_Capstone_Report.pdf
    └── Developer_Tech_Trends_2024_Capstone_Report.pptx
```

## Dashboard Gallery

### Google Looker Studio (3 Tabs, 12 Panels)
| Tab 1: Current Technology Usage | Tab 2: Future Technology Trends | Tab 3: Demographics |
| :---: | :---: | :---: |
| ![Looker Tab 1](assets/looker_tab_1.png) | ![Looker Tab 2](assets/looker_tab_2.png) | ![Looker Tab 3](assets/looker_tab_3.png) |

### IBM Cognos Analytics Export
| Page 1 | Page 2 | Page 3 | Page 4 |
| :---: | :---: | :---: | :---: |
| ![Cognos 1](assets/cognos_page_1.png) | ![Cognos 2](assets/cognos_page_2.png) | ![Cognos 3](assets/cognos_page_3.png) | ![Cognos 4](assets/cognos_page_4.png) |

## Live Dashboard

* Google Looker Studio: https://datastudio.google.com/s/vnVgAu4ahwk
