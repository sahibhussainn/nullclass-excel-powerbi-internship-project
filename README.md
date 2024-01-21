# NullClass Data Analyst Internship Projects 

This repository contains the two data analytics projects I completed for my Data Analyst internship assignment at NullClass. Both projects cover the full workflow—cleaning messy raw data, creating calculated columns and measures, building interactive dashboards, and writing clear business findings.

---

## Repository Structure

* `Raw_Datasets/` — Original raw Excel files (`Event_Registrations.xlsx` and `Orders Raw.xlsx`)
* `Analysis/` — Final Excel dashboard (`Event_Registration_Analysis.xlsx`) and Power BI report (`Order Analysis.pbix`)
* `Output_Screenshots/` — Dashboard and summary screenshots for both projects
* `NULL CLASS(Data Analyst Internship Assignment).docx` — Assignment details and problem statements
* `sahibhussain(NC31231).png` — Internship Completion Certificate

---

## Project 1: Event Registration & Demographic Analysis (Microsoft Excel)

### Business Problem
An organization hosting multiple career and tech events wanted to understand who is registering for their sessions, how people are finding out about them, and how many actually attend. The goal was to clean the raw dataset and build an interactive Excel dashboard using Pivot Tables and slicers.

### Tools Used
* Microsoft Excel (Power Query, Pivot Tables, Charts, Slicers)

### Data Cleaning & Steps Performed
1. Opened the raw file in Power Query and fixed all column data types.
2. Replaced missing `Age` values with the average age.
3. Replaced missing `Gender` values with `"Prefer not to say"` and fixed inconsistent labels (`M` / `MALE` → `Male`, `FEMALE` → `Female`, etc.).
4. Replaced missing values in `City`, `Education Level`, and `Registration Source` with `"Others"`, and missing `Occupation` values with `"Unknown"`.
5. Created a calculated column for `Age Group`: `18–29` as Youth, `30–60` as Adult, and above 60 as Senior.
6. Built an interactive Excel dashboard with Pivot Tables, charts, and slicers, and wrote 8 key findings.

### Key Findings
* **Age Group:** Most people who signed up were Adults (1,064)—more than double the number of Youths (403)—while very few Seniors (33) registered.
* **Education Level:** Undergraduates had the highest number of sign-ups (551), followed by Graduates (394) and Postgraduates (305). Diploma holders (168) and Unknown entries (82) were the lowest.
* **Gender:** More males (755) registered than females (663), and 82 people chose not to mention their gender.
* **Registration Source:** People mostly found the event through LinkedIn (307) and the Website (305), though College Email (296), WhatsApp (285), and Friend Referrals (285) brought in almost the same number of people.
* **City:** Sign-ups were almost equal across all major cities. Dhanbad (193), Bokaro (190), and Ranchi (189) were at the top, while only 30 people came from other places.
* **Event Type:** The Resume Building Session was the top choice (316), closely followed by the Data Analytics Workshop (308). The Business Seminar had the least interest (285).
* **Occupation:** Students made up the biggest part of the crowd (614), followed by Working Professionals (413) and Job Seekers (369), while only 83 Self-Employed people joined.
* **Attendance Outcome:** A large number of people who registered actually showed up (1,082), while 284 did not attend and 134 cancelled their spots.

### Dashboard & Findings Preview

**Excel Dashboard**
<img src="Output_Screenshots/event_registration_&_demographic_analysis_excel_dashboard.png" alt="Event Registration Excel Dashboard" width="850"/>

**Summary Findings**
<img src="Output_Screenshots/event_registration_&_demographic_analysis_excel_findings.png" alt="Event Registration Summary Findings" width="850"/>

---

## Project 2: Order Cancellation & Delivery Analysis (Power BI)

### Business Problem
An e-commerce business tracks customer orders, payment methods, order statuses, and delivery dates. The operations team needed a Power BI dashboard to monitor cancellation rates, see what is driving cancellations, and check how reliably orders are being delivered on time.

### Tools Used
* Power Query (Data Cleaning, Removing Duplicates, Handling Nulls & Invalid Values)
* Microsoft Power BI & DAX (Calculated Columns, KPI Measures, Charts, Slicers)

### Data Cleaning & Modeling Steps
1. Opened `Orders Raw.xlsx` in Power Query and removed duplicate `Order_ID` rows.
2. Replaced missing `Customer Age` values with the mean (only 33 out of 2,200 rows were null).
3. Replaced missing values in `Customer Gender`, `Product Category`, and `Payment Method` with `"Unknown"`, and missing `City` values with `"Others"`.
4. Filtered out 2 rows that had invalid negative values in `Order Value (INR)`.
5. Standardized all inconsistent labels in the `Order Status` column.
6. Left `Actual Delivery Date` and `Delivery Days` nulls as blank for non-delivered orders, and recalculated `Delivery Days` using `Actual Delivery Date - Ship Date`.
7. Created a `Delivery Status` calculated column using nested `IF` and `BLANK()` to label delivered orders as On-Time or Delayed.
8. Built 7 DAX KPI measures—`Total Orders`, `Cancelled Orders`, `Cancellation Rate`, `Delivered Orders`, `Avg Delivery Days`, `Delivery OnTime`, and `Delivery Delayed`—using `CALCULATE`, `SUM`, `COUNT`, `AVERAGE`, and `IF` / nested `IF` functions.
9. Designed the interactive Power BI dashboard and wrote a brief operational summary.

### Key Findings
* **Overall Orders:** Most orders were delivered (76.48%), while 221 orders were cancelled (10.05% cancellation rate). The rest were either returned or still in transit.
* **Cancellations:** Home & Kitchen and Books had the most cancellations. By city, Bokaro (39) and Jamshedpur (34) were the highest. For payment methods, Net Banking had the most cancellations (61).
* **Delivery Speed:** On average, orders took 7.95 days to be delivered. Over 1,000 orders arrived on time, but 603 orders were late.
* **Slowest Areas:** Bokaro had the slowest deliveries at 8.8 days. By category, Unknown items (9.5 days) and Books (8.5 days) took the longest, while Beauty was the fastest (7.6 days).

### Areas Needing Operational Attention
* **Fix Bokaro Shipping:** Bokaro has both the highest cancellations (39) and the slowest delivery time (8.8 days), so delivery partners there need to be checked first.
* **Reduce Delays:** Having 603 late orders is high. The team should look into dispatch and courier delays to bring the 7.95-day average down.
* **Check Net Banking:** Look into why Net Banking has the most cancellations (61), such as payment failures or slow order confirmations.

### Dashboard & Findings Preview

**Power BI Dashboard**
<img src="Output_Screenshots/order_cancellation_&_delivery_analysis_powerbi_dashboard.png" alt="Order Cancellation and Delivery Power BI Dashboard" width="850"/>

**Brief Summary**
<img src="Output_Screenshots/order_cancellation_&_delivery_analysis_powerbi_findings.png" alt="Order Cancellation and Delivery Summary Findings" width="850"/>

---

## Internship Certificate

<img src="sahibhussain(NC31231).png" alt="NullClass Data Analyst Internship Certificate" width="750"/>
