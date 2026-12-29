# Marketing Performance Dashboard

A training project analyzing advertising performance in Facebook Ads and Google Ads.

**[View the dashboard on Tableau Public](https://public.tableau.com/views/MarketingPerformanceDashboard_17979822327730/Dashboard1)**
**[view videopresentation] (https://www.loom.com/share/7c5ab6d35d724ce8acad5d61d989b7ce)

## Goal
To understand what advertising results cost, which campaigns are more efficient, and whether leads grow along with spend.

## Tools
- SQL (PostgreSQL), DBeaver
- Tableau Public

## Data
- `facebook_ads_basic_daily`: daily Facebook Ads statistics
- `facebook_campaign`, `facebook_adset`: campaign and ad set lookup tables
- `google_ads_basic_daily`: daily Google Ads statistics

## What was done
- Joined lookup tables (`LEFT JOIN`) and combined both platforms (`UNION ALL`)
- Handled missing values (`COALESCE`) and UTM tags (`CASE`)
- Calculated CTR, CPC, CPM, CPL, ROMI and lead conversion rates
- Built an interactive dashboard with a metric parameter, filters and a filter action

## Key results
| Metric | Value |
| Spend | 28,622,067 |
| Leads | 12,256 |
| CTR | 0.90% |
| CPL | 2,335.35 |
| ROMI (value / spend) | 122% |

## Insights
- The correlation between monthly spend and leads is 0.78: a strong positive relationship, which does not prove causation.
- In mid-2022, cost per lead rose sharply on both platforms.
- The Brand campaign has the most expensive leads, while Discounts and Crazy discounts have the cheapest.


