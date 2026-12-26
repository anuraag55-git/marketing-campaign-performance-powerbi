![Marketing analytics project banner](assets/project-banner.svg)

# Marketing Campaign Performance — Power BI

**A three-page Power BI report for exploring campaign spend, revenue, platform performance, conversion stages, audience segments and regional patterns.**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-6C63A8)

## Business question

How do campaign outcomes vary across channels, campaign types, audience groups and regions? This report brings high-level campaign indicators and more focused comparisons into one interactive Power BI file.

## Report pages

### 1. Campaign Overview

![Campaign Overview — Power BI report screenshot](Campaign-Overview.png.png)

Provides the top-level campaign performance view. The repository also contains a second copy of this exported image named `Screenshot 2026-08-29 153035.png`.

### 2. Platform & Funnel

![Platform and Funnel — Power BI report screenshot](Platform-Funnel.png.png)

Supports platform comparison and review of the conversion funnel.

### 3. Audience & Region

![Audience and Region — Power BI report screenshot](Audience-Region.png.png)

Supports audience-segment and geographic comparisons.

These are the PNG report exports committed with the project. Use the PBIX file for interactive filtering; the static images do not preserve slicer interaction or drill-down.

## KPI coverage

The existing project documentation identifies the following business measures:

| KPI | Interpretation |
|---|---|
| Total Spend | Campaign investment |
| Total Revenue | Revenue attributed in the report |
| ROI | Return relative to campaign spend |
| CTR | Click-through rate |
| Conversion Rate | Conversion relative to the report's defined denominator |
| CPC | Cost per click |
| CPM | Cost per thousand impressions |
| CAC | Customer acquisition cost |

**Measure definitions:** The PBIX is the source of truth for the DAX expressions, denominators and filter context. The binary report was not introspected in this documentation pass, so this README does not invent formulas, transformation steps, relationship cardinalities or numeric findings.

## Analytical workflow

<p align="center">
  <img src="assets/workflow-overview.svg" alt="CAMPAIGN ANALYTICS · POWER BI — workflow diagram" width="100%">
</p>

```mermaid
flowchart TD
  A[Campaign source data] --> B[Power Query]
  B --> C[Prepared tables]
  C --> D[Power BI data model]
  D --> E[DAX measures]
  E --> F[Campaign Overview]
  E --> G[Platform & Funnel]
  E --> H[Audience & Region]
  I[Report slicers and filters] --> F
  I --> G
  I --> H
```

The workflow describes the report's documented analytical layers. Exact source queries and model relationships should be confirmed in Power BI Desktop before being treated as implementation specifications.

## Open the report

1. Install **Microsoft Power BI Desktop** on Windows.
2. Clone or download this repository.
3. Open `Marketing Campaign Performance Dashboard.pbix` in Power BI Desktop.
4. If Power BI requests a data-source path or credentials, configure the source expected by the report.
5. Review the three report pages and interact with the available slicers and filters.

The PBIX file is included at the repository root. This repository does not currently document a separate data-refresh or gateway deployment process.

## Repository contents

```text
.
├── Marketing Campaign Performance Dashboard.pbix
├── Campaign-Overview.png.png
├── Platform-Funnel.png.png
├── Audience-Region.png.png
├── Screenshot 2026-08-29 153035.png
├── assets/
│   └── project-banner.svg
└── README.md
```

## Visual and interaction notes

- The screenshots are static exports, not an interactive embedded report.
- Some visuals in the current PBIX are disabled or inactive; their state should be reviewed in Power BI Desktop before presenting the report as fully interactive.
- KPI values depend on report filters, source data and measure definitions.
- Regional and audience differences are descriptive and should not be presented as causal conclusions without further analysis.

## Validation status

The PBIX and three page exports are present in the repository. The screenshots were checked against the committed file names and linked directly above. The PBIX could not be opened or executed in Power BI Desktop from the connected GitHub environment; DAX formulas, Power Query steps, model relationships, refresh behaviour and disabled visual details were therefore not independently validated here.

## Future improvements

- Export and document the DAX definitions for the main KPIs.
- Record the dataset source, schema, data dictionary and refresh process.
- Document model relationships and Power Query transformations.
- Add a concise, filter-aware insight summary with exact figures and context.
- Review and either enable, replace or explain disabled visuals.

## Author

**Popuri Anuraag** · [GitHub](https://github.com/anuraag55-git)
