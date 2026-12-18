---
layout: default
title: Transportation Cost Estimation and Forecasting
permalink: /projects/om-621-transportation-cost/
---

# OM 621 | Transportation Cost Estimation and Forecasting

[Back to portfolio]({{ '/' | relative_url }}) · [View the assignment repository](https://github.com/dannyr742/OM621_Ramirez)

## Project Overview

Freight invoices can arrive weeks after a shipment, leaving managers with an incomplete view of costs when they make budget and pricing decisions. I proposed a reporting pilot for San Diego Seal, analyzed 208,799 course records in Python, and built a Power BI report to explore historical spending and future costs.

## 1. Frame the decision and propose a pilot

My three-minute story asks the supply chain director to sponsor a **90-day pilot**. The pilot would estimate charges for shipments that have already moved, reconcile estimates when invoices arrive, and give budget owners a separate three-month forecast against budget.

[Read the full three-minute story and storyboard](https://github.com/dannyr742/OM621_Ramirez#assignment-1)

## 2. Measure invoice delays and spending patterns

I calculated the time between shipping and invoicing, compared delays across modes, and aggregated invoice amounts by shipping month. The median delay was **60 days** for less-than-container-load shipments, **31 days** for full-container-load shipments, and **one day** for parcel shipments. Recorded costs declined each December even as annual spending increased over the three-year period.

![Boxplots comparing invoice delays across transportation modes](https://raw.githubusercontent.com/dannyr742/OM621_Ramirez/main/plots/q4_delay_mode.png)

[Open the Python notebook](https://github.com/dannyr742/OM621_Ramirez/blob/main/notebooks/assignment_2.ipynb)

## 3. Build a report for exploring costs and forecasts

The report combines the transportation, site, and division data. The Delay Analysis page compares invoice delays by mode, and Forecasting by Mode lets visitors select a mode and inspect its historical monthly costs and **12-month forecast**.

![Power BI forecasting page with a transportation mode selected](https://raw.githubusercontent.com/dannyr742/OM621_Ramirez/main/powerbi/forecasting-by-mode.png)

[View the Power BI walkthrough](https://github.com/dannyr742/OM621_Ramirez#assignment-3) · [Open the PBIX file](https://github.com/dannyr742/OM621_Ramirez/blob/main/powerbi/assignment3.pbix)

## What I Would Validate in a Pilot

I would link shipments to final invoices, check how closely outstanding-cost estimates match actual charges, and compare the forecast against a seasonal baseline before using it for operational decisions.