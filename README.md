
# NullClass Data Analyst Internship Projects

## Overview

This repository contains two data analysis projects completed as part of my Data Analyst internship at NullClass. Both projects cover data cleaning, transformation, analysis, dashboard development and reporting using Microsoft Excel and Power BI.

---

## Project 1: Event Registration & Demographic Analysis

### Business Problem

An event organiser wanted to understand its audience, identify which groups and locations received the most registrations, and compare attendance, cancellations and no-shows to support future event planning.

### Dataset

- Source: Internship assignment dataset
- File: `Event_Registrations.xlsx`
- Total registrations analysed: 1,500
- Key fields: Age, gender, education level, occupation, city, event name, registration source and attendance status.

### Tools Used

- Microsoft Excel
- Power Query
- PivotTables and PivotCharts
- Excel formulas
- Slicers

### Methodology

1. Reviewed the raw dataset for missing values, inconsistent entries and incorrect data types.
2. Cleaned and transformed the data using Power Query.
3. Replaced missing age values with the average age.
4. Standardised values in gender, city, education level, occupation and registration source.
5. Created an age group column to classify registrations into Youth, Adult and Senior groups.
6. Used PivotTables to analyse registration patterns across demographic groups, cities, event types and registration sources.
7. Calculated attendance, cancellation and no-show rates.
8. Built an interactive Excel dashboard and prepared a summary of the findings.

### Key Metrics

| Metric | Value |
|---|---:|
| Total Registrations | 1,500 |
| Top Age Group | Adult |
| Top Occupation | Student |
| Attendance Rate | 72.13% |
| Cancellation Rate | 8.93% |
| No-Show Rate | 18.93% |

### Key Findings

- **Age Group:** Adults accounted for the most registrations (1,064), followed by Youth (403) and Seniors (33).
- **Education Level:** Undergraduates had the highest number of registrations (551), followed by Graduates (394) and Postgraduates (305).
- **Gender:** Male registrations (755) were higher than female registrations (663). The remaining 82 were classified as "Prefer not to say".
- **Registration Source:** LinkedIn (307) and the website (305) received the most registrations, although College Email, WhatsApp and Friend Referrals had similar registration counts.
- **City:** Registrations were fairly evenly distributed across the eight named cities. Dhanbad (193), Bokaro (190) and Ranchi (189) recorded the highest counts.
- **Event Type:** The Resume Building Session received the most registrations (316), followed by the Data Analytics Workshop (308). The Business Seminar received the fewest registrations (285).
- **Occupation:** Students formed the largest registration group (614), followed by Working Professionals (413) and Job Seekers (369).
- **Attendance:** Out of 1,500 registrations, 1,082 attended, 284 were no-shows and 134 were cancelled.

### Dashboard

The Excel dashboard contains:

- 6 KPI cards
- 8 charts covering registration patterns, demographics and attendance outcomes
- 4 slicers for occupation, education level, gender and age group
- A separate worksheet containing the key findings

**Excel Dashboard**

<img src="Output_Screenshots/event_registration_&_demographic_analysis_excel_dashboard.png" alt="Event Registration Excel Dashboard" width="100%"/>

**Summary Findings**

<img src="Output_Screenshots/event_registration_&_demographic_analysis_excel_findings.png" alt="Event Registration Summary Findings" width="100%"/>

---

## Project 2: Order Cancellation & Delivery Analysis

### Business Problem

An e-commerce business wanted to understand its order cancellation patterns and delivery performance. The objective was to compare cancellations across product categories, cities and payment methods, and identify areas where delivery operations may need attention.

### Dataset

- Source: Internship assignment dataset
- File: `Orders Raw.xlsx`
- Total orders analysed after cleaning: 2,198
- Key fields: Order ID, product category, city, payment method, order status, ship date, promised delivery date and actual delivery date.

### Tools Used

- Microsoft Power BI
- Power Query
- DAX

### Methodology

1. Imported the raw order dataset into Power BI using Power Query.
2. Reviewed the data for duplicate records, missing values, inconsistent entries and incorrect data types.
3. Replaced missing customer age values with the average age.
4. Handled missing categorical values and standardised order status labels.
5. Removed two records with invalid negative order values.
6. Retained blank delivery values for orders that had not been delivered.
7. Calculated delivery time using the difference between the actual delivery date and ship date.
8. Created a calculated column to classify delivered orders as On Time or Delayed by comparing actual and promised delivery dates.
9. Created DAX measures for order counts, cancellation rates, average delivery time and delivery performance.
10. Built an interactive Power BI dashboard and prepared a summary of the findings and recommendations.

### Key Metrics

| Metric | Value |
|---|---:|
| Total Orders | 2,198 |
| Delivered Orders | 1,681 |
| Cancelled Orders | 221 |
| Cancellation Rate | 10.05% |
| Average Delivery Time | 7.91 days |
| On-Time Deliveries | 742 |
| Delayed Deliveries | 939 |
| On-Time Delivery Rate | 44.14% |
| Delayed Delivery Rate | 55.86% |

Delivery performance metrics are calculated for delivered orders.

### Key Findings

- **Order Status:** Of the 2,198 orders, 1,681 (76.48%) were delivered, 221 (10.05%) were cancelled, 182 (8.28%) were in transit and 114 (5.19%) were returned.
- **Product Category:** Home & Kitchen recorded the most cancellations (44), followed by Books (42) and Clothing (39).
- **City:** Bokaro recorded the highest cancellation count (39), followed by Jamshedpur (34) and Bhubaneswar (30).
- **Payment Method:** Net Banking recorded the most cancellations (61), followed by Credit Card (45) and UPI (43).
- **Delivery Performance:** The average delivery time was 7.91 days. Out of 1,681 delivered orders, 742 arrived on time and 939 arrived late.
- **Delivery Time by City:** Bokaro had the longest average delivery time among named cities at 8.8 days.
- **Delivery Time by Category:** Orders with an unknown product category had the longest average delivery time (9.5 days), followed by Books (8.3 days). Beauty had the lowest displayed average at 7.7 days.

### Recommendations

1. **Review delivery operations in Bokaro:** Bokaro recorded both the highest cancellation count and the longest average delivery time among named cities. Its delivery operations should be investigated.
2. **Reduce delivery delays:** With 55.86% of delivered orders arriving late, possible dispatch and courier delays should be investigated.
3. **Investigate Net Banking cancellations:** Review cancellation records and payment processes to identify possible reasons for the higher cancellation count.

### Limitations

Cancellation counts do not necessarily indicate higher cancellation rates across individual groups. The available data identifies cancellation and delivery patterns but does not establish their exact causes.

### Dashboard

The Power BI dashboard contains:

- 5 KPI cards covering order volume, cancellation rate and delivery performance
- 6 charts covering cancellation patterns, average delivery time and order status distribution
- 3 slicers for payment method, order status and product category
- A separate report page containing findings and recommendations

**Power BI Dashboard**

<img src="Output_Screenshots/order_cancellation_&_delivery_analysis_powerbi_dashboard.png" alt="Order Cancellation and Delivery Power BI Dashboard" width="100%"/>

**Summary Findings**

<img src="Output_Screenshots/order_cancellation_&_delivery_analysis_powerbi_findings.png" alt="Order Cancellation and Delivery Summary Findings" width="100%"/>

---

## Repository Structure

| File / Folder | Description |
|---|---|
| `Raw_Datasets/` | Original Excel datasets |
| `Analysis/` | Excel analysis workbook and Power BI report |
| `Output_Screenshots/` | Dashboard and summary screenshots |
| `NULL CLASS(Data Analyst Internship Assignment).docx` | Assignment details and business problem statements |
| `sahibhussain(NC31231).png` | Internship completion certificate |
| `README.md` | Project documentation |

## Internship Certificate

<img src="sahibhussain(NC31231).png" alt="NullClass Data Analyst Internship Completion Certificate" width="75%"/>
