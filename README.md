# olist-ecommerce-kpi-dashboard
Project Summary: KPI Dashboard with Metric Dictionary and Data-Quality Checks — Olist E-Commerce
Tools: SQL (SQLite), Python (pandas, numpy), Power BI | Dataset: Public Olist Brazilian E-Commerce (Kaggle, 9 tables, 99,441 orders, 1 Jan 2017 – 19 Aug 2018)
1. Project Objective
The goal of this project was to build a reliable monitoring dashboard for an online marketplace where every KPI is strictly defined, reconciled to the source tables, and audited for data freshness and unexplained anomalies.
2. Data Scope & What Was Built
Starting with 99,441 raw orders across 9 linked tables, the analysis window was capped at 1 Jan 2017 to 19 Aug 2018 because order volume drops sharply after 21 Aug 2018 and both order_items and order_reviews stop in early September.
Built a metric dictionary of 11 KPIs (definition, formula, grain, source, data status, caveat), SQL KPI tables, and a 4-page Power BI dashboard (Overview, Inventory [simulated], Data Quality, and Metric Dictionary).

Clearly labelled every KPI by how it was obtained:

Real: Revenue, orders, average order value, rate of sale, cancellation rate, stock-out rate (orders with status unavailable), and late delivery rate.

Proxy: Order-to-delivery conversion (no website traffic data) and dissatisfaction rate (1–2 star reviews, used as a proxy since there is no returns table).
3. Reconciliation (SQL)

Weekly KPI tie-out: Matches the source exactly — R$ 13,312,577.43 in revenue, 110,429 units, and 96,731 orders.

Payments vs. items bridge: Total payments (R$ 16,008,872.12) exceed item price plus freight (R$ 15,843,553.24) by R$ 165,318.88. This gap is fully explained with R$ 0.00 unexplained difference: R$ 162,591.95 is payments on orders without items (likely cancelled or unavailable), R$ 2,870.39 is net extra paid across 98,665 matched orders, and -R$ 143.46 is items on one order without payment. Revenue is therefore based on item prices, not payments.
4. Data-Quality Checks & Key Findings
A log of 22 automated checks yielded 12 explained, 4 passed, 3 flagged, 2 unverified, and 1 unexplained:
Freshness & Volume Flags: order_items ends on 3 Sep 2018 (44 days behind orders/payments) and order_reviews ends on 31 Aug 2018 (47 days behind). Daily orders fall below 20% of the trailing 28-day median starting 28 Aug 2018.

Black Friday Spike (Genuine Event): Revenue during the week of 20 Nov 2017 reached R$ 405,241 (2.7× the prior 8-week median), confirming it as a genuine event rather than a data error.

Late Deliveries Drive Dissatisfaction: Monthly dissatisfaction spikes closely track late deliveries — Nov 2017 (14.3% late, 16.6% low reviews), Feb 2018 (16.0%, 19.4%), and Mar 2018 (21.4%, 21.2%), compared to 1%–8% late in other complete months. Late orders were 4.6× to 6.6× more likely to receive a 1–2 star review (e.g., Mar 2018: 62.0% vs. 10.3% for on-time orders).

Computers Category Burst (Aug 2017): The week of 28 Aug 2017 was flagged due to the computers category generating R$ 51,900 5. Business Recommendation
Track the late delivery rate weekly as the leading indicator of customer dissatisfaction, set an alert threshold above 10% (complete months stayed at 8.4% or below outside the three spike months), and display the data as-of date on every dashboard page.vs. R$ 0 in the prior four weeks (~29% of that week's revenue), despite normal order counts.
6. Limitations

Covers a single Brazilian marketplace (2016–2018), so findings may not generalise to other platforms.

Conversion is order-to-delivery rather than visit-to-purchase; returns are proxied by low reviews; each item row is treated as one unit due to the lack of a quantity column.

Inventory KPIs are simulated under a 4-week cover rule, which drives the high stock levels in late December.

Root causes of the Feb–Mar 2018 delivery delays are not in the data, and the May 2018 revenue dip remains unverified.

Simulated: Sell-through % and days of inventory (modelled from real sales using a 4-week cover rule to demonstrate the method, not as findings about Olist).
