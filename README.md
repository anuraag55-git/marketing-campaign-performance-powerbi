![Project banner](assets/project-banner.svg)

<div align="center">

# Marketing Campaign Performance Analytics Dashboard

**Explore campaign spend, revenue, engagement and conversion performance with Power BI**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-6C63A8?style=for-the-badge)

</div>

## Business Overview

This project presents an interactive Power BI dashboard for analysing multi-channel marketing campaign performance across platforms, campaign types, audience segments and regions.

It is designed to help users move from high-level performance monitoring to more focused comparisons of channels, conversion stages and audience groups.

## Dashboard Walkthrough

| Page | What it helps explore |
|---|---|
| **Campaign Overview** | Campaign spend, revenue, ROI, click-through rate and conversion performance |
| **Platform & Funnel** | Platform comparisons and the campaign conversion funnel |
| **Audience & Region** | Performance differences across audience segments and geographic regions |

## Key Performance Indicators

| KPI | Business question |
|---|---|
| Total Spend | How much was invested in campaigns? |
| Total Revenue | How much revenue was attributed to campaigns? |
| Return on Investment (ROI) | How does attributed return compare with spend? |
| Click-Through Rate (CTR) | How effectively do campaigns generate clicks? |
| Conversion Rate | How effectively do clicks or interactions become conversions? |
| Cost Per Click (CPC) | What is the average cost of a click? |
| Cost Per Mille (CPM) | What is the cost per thousand impressions? |
| Customer Acquisition Cost (CAC) | What is the cost associated with acquiring a customer? |

*Use the definitions and calculation logic in the Power BI model as the source of truth for each metric.*

## Analysis Highlights

- Monitor campaign-level spend and revenue
- Compare performance across marketing platforms
- Review conversion-funnel movement
- Explore audience-segment differences
- Compare regional campaign outcomes
- Use interactive slicers to focus the report

## Analytical Flow

```mermaid
flowchart TD
    A[Campaign data] --> B[Power Query]
    B --> C[Data preparation]
    C --> D[Data model]
    D --> E[DAX measures]
    E --> F[Campaign overview]
    E --> G[Platform and funnel analysis]
    E --> H[Audience and regional analysis]
```

## Tools and Technologies

| Tool | Role |
|---|---|
| Power BI | Interactive dashboard and visual analytics |
| Power Query | Data preparation and transformation |
| DAX | Measures and KPI calculations |
| Data modelling | Relationships and analytical structure |
| Data visualization | KPI cards, comparisons, trends and funnel views |

## How to Explore the Dashboard

1. Open the Power BI report file included in this repository using **Power BI Desktop**.
2. Allow the report to load its data model and visuals.
3. Start with **Campaign Overview** to understand the high-level metrics.
4. Move to **Platform & Funnel** to compare channels and conversion stages.
5. Open **Audience & Region** to examine segment and geographic patterns.
6. Use the available slicers to narrow the analysis and compare subsets.

The report file and any required data files must remain in their expected relative locations. If a data-source prompt appears, follow the source configuration used by the project.

## Repository Contents

The Power BI report is the primary deliverable. Review the files included in the repository for the report, source data and any supporting material. This README intentionally does not assume filenames or external data-source credentials that have not been confirmed.

## Dashboard Screenshots

These previews are the actual PNG exports stored in this repository. They show the report pages as built in Power BI; use the PBIX file for interactive filtering and drill-down.

### Campaign Overview

![Campaign overview report page](Campaign-Overview.png.png)

### Platform and Funnel

![Platform and funnel report page](Platform-Funnel.png.png)

### Audience and Region

![Audience and region report page](Audience-Region.png.png)

[Open the Power BI report file](Marketing%20Campaign%20Performance%20Dashboard.pbix) · [Browse repository files](https://github.com/anuraag55-git/marketing-campaign-performance-powerbi)

## Interpretation Notes

- KPI values depend on the source data, filters and DAX definitions.
- ROI and conversion calculations should be interpreted using the report's own measure definitions.
- Regional and audience comparisons describe the dataset and should not automatically be treated as causal findings.

## Future Enhancements

- Add clear screenshots of all three report pages
- Document the dataset source, schema and refresh process
- Include the DAX definitions for the principal KPIs
- Add a short set of business questions and evidence-backed findings
- Document any data-cleaning assumptions and model relationships

---

<div align="center">

**Turning campaign data into clearer marketing performance insights.**

</div>
