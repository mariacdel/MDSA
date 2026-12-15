# Data Science Portfolio: Professional Experience & Master's Coursework

**Master of Data Science and Analytics, University of Calgary (3.8/4 GPA)**

This portfolio has two parts:
- **Professional Experience:** Power BI dashboards and data pipelines I built in my role at work.
- **Academic Work:** assignments and final projects from my Master of Data Science and Analytics program.

**Skills:** Power BI · DAX · Power Query · Data Warehousing · API Integration · Data Modelling · Automated Reporting

---

## Professional Experience: Power BI Dashboards

The following dashboards were built through my employment for business clients, separate from my Master's coursework. Screenshots can be found in the [Images](./images) folder within this repository.

> ⚠️ **IMPORTANT:**
> *All data shown in screenshots has been modified (including potential identifiers) to protect client privacy.*

---

### Staples Spend Analytics Dashboard

An executive-level Power BI dashboard providing an overview of spending activity for a Staples business account. The Executive Summary highlights year-to-date spend, year-over-year changes, average monthly spend, order volume, average order value, fill rate, and key spending trends.

Additional pages break the data down by site and cost centre, product category and department, monthly and fiscal-year trends, and individual transaction-level records.

![Staples Spend Analytics](./images/Sample_Staples.png)

---

## Logistics Reporting Suite (API Data)

**Data pipeline:** Route and delivery data came from an external logistics platform outside the company's systems. The data is pulled through the platform's API into the company data warehouse, where a dedicated reporting table was built for Power BI to connect to. The pipeline refreshes automatically every day, so operations managers always work from current data to flag drivers for follow-up and investigate large discrepancies between planned and actual performance.

---

### Logistics Driver Duration Report

A Power BI report offering a detailed view of driver route duration performance. It compares planned versus actual route times, highlights duration variances, and summarizes key measures such as total routes, average actual hours, average minutes per stop, and time saved or lost against plan.

Users can filter by reporting period, route code, and driver to review daily route-level results, compare individual performance against fleet averages, flag incomplete records, and monitor efficiency trends over time.

![Logistics Driver Duration Report](./images/Sample_Logistics_Duration%20Report%20Tab.png)

---

### Logistics Driver Performance Watchlist

A Power BI report that identifies drivers with repeated schedule or route-duration outliers during the selected reporting period. Schedule outliers are routes that started or finished more than 30 minutes off plan; duration outliers are routes that ran more than 30 minutes longer or shorter than planned.

The report classifies drivers into **watch** and **chronic** performance categories, provides route-level details for follow-up, and includes an eight-week trend view showing whether outlier patterns are improving, worsening, or recurring. Interactive filters allow analysis by date, route code, and driver.

![Logistics Driver Performance Watchlist](./images/Sample_Logistics_Performance%20Watchlist%20Tab.png)

---

### Logistics Delivery Service Performance

A Power BI report tracking stop completion and on-time delivery by driver. It summarizes total stops, active drivers, completion rate, service success rate (stops delivered early or on time), and the number of drivers falling below a 50% service target.

Visuals break down stop status (completed, arrived, unknown), delivery timing (early, on time, late), and the distribution of drivers by on-time rate, with per-driver charts measured against the service target. A driver-level summary table flags drivers below the on-time threshold. Filters allow analysis by reporting period, route code, and driver.

![Logistics Delivery Service Performance](./images/Sample%20Co%20Delivery%20Service%20Performance.png)

---

## List of Courses

1. **DATA601** – Working with Data and Visualization
2. **DATA602** – Statistical Data Analysis
3. **DATA603** – Statistical Modelling with Data
4. **DATA604** – Working with Data at Scale
5. **DATA605** – Actionable Visualization and Analytics
6. **DATA606** – Statistical Methods in Data Science
7. **DATA607** – Machine Learning
8. **DATA608** – Developing Big Data Applications
