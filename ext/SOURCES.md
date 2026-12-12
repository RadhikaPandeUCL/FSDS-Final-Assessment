# Data Sources

## Provided Data
**Inside Airbnb London listings and calendar**, via the CASA mirror: https://orca.casa.ucl.ac.uk/~jreades/data/
- Main snapshot: 17 September 2026 (listings and calendar)
- Earlier listings snapshots used for the trend: Feb 2016, Nov 2019, Nov 2020, Nov 2021, Sep 2022, Sep 2023, Jun 2024, Jun 2025
- Original source: Inside Airbnb, https://insideairbnb.com

**Boroughs.gpkg**: London borough boundaries, from the FSDS module repository: https://github.com/jreades/fsds/tree/master/data/src

## External Data Sources

**1. LiveTable125.ods**
- **Name:** Live Table 125: Dwelling stock estimates by local authority district
- **Source:** https://www.gov.uk/government/statistical-data-sets/live-tables-on-dwelling-stock-including-vacants
- **Publisher:** MHCLG
- **Last updated:** 26 November 2026
- **Downloaded:** 29 November 2026
- **Notes:** We use the unrounded sheet. 2025 figures are provisional [p]. Technical notes: https://www.gov.uk/government/statistics/dwelling-stock-estimates-in-england-2025/dwelling-stock-estimates-england-31-march-2025-technical-notes

**2. popr_local.xlsx**
- **Name:** Price Index of Private Rents, UK: monthly price statistics
- **Source:** https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/priceindexofprivaterentsukmonthlypricestatistics
- **Publisher:** ONS
- **Last updated:** 18 November 2026
- **Downloaded:** 29 November 2026
- **Notes:** No data for the City of London, so it is excluded from rent comparisons.

**3. ashe_table8_7a_annual_pay_gross_2026prov.xlsx**
- **Name:** Annual Survey of Hours and Earnings (ASHE), Table 8.7a: annual gross pay by place of residence, 2026 provisional
- **Source:** CHECK (the ONS ASHE Table 8 page you downloaded from)
- **Publisher:** ONS
- **Last updated:** CHECK
- **Downloaded:** CHECK
- **Notes:** We use the "All" sheet (all employees) and the median.

## Explored but not used in the final analysis
Live Table 100 (MHCLG), Census 2021 TS054 Tenure and TS041 Households (ONS), MSOA 2021 boundaries (GLA), MSOA names (House of Commons Library).