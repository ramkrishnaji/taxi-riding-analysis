# Taxi Fare & Operations Analysis Dashboard (Power BI)

An end-to-end business intelligence solution that analyzes **150,000 ride bookings** in the Delhi/NCR area. This dashboard transforms raw, transactional taxi data into interactive operational insights—diagnosing cancellation root causes, assessing driver and rating distributions, and evaluating vehicle type performance to maximize booking completions and revenue.

---

## 📊 Project Overview & Key Metrics

This project is built to help ride-hailing stakeholders make data-driven decisions to reduce cancellations and optimize vehicle dispatch. 

* **Total Bookings Analyzed**: 150,000 rides
* **Completed Revenue**: ₹47.26M (out of ₹51.85M total value)
* **Ride Completion Rate**: 62.0% (93,000 completed rides)
* **Overall Cancellation Rate**: 25.0% (37,500 cancelled rides)
  * *Cancelled by Drivers*: 27,000 rides (18.0%)
  * *Cancelled by Customers*: 10,500 rides (7.0%)
* **Unresolved Bookings (No Driver Found)**: 10,500 (7.0%)
* **Average Ride Distance**: 24.64 km
* **Average Ratings**: Customer Rating: **4.40/5** | Driver Rating: **4.23/5**

---

## 📁 Repository Structure

```
├── rideBookings.csv     # Raw dataset containing 150,000 ride booking records
├── tf.pbix              # Main Power BI dashboard file (with data model & visuals)
├── tf.pdf               # Exported PDF report for instant in-browser viewing
├── README.md            # Project documentation and analysis summary
```

---

## 🛠️ Data Modeling & Feature Engineering (DAX)

To build a high-performing analytical model, several custom metrics and dimensions were engineered using DAX (Data Analysis Expressions) and Power Query:

### Key DAX Measures
* **Total Revenue**:
  ```dax
  Total Revenue = SUM('rideBookings'[Booking Value])
  ```
* **Cancellation Rate**:
  ```dax
  Cancellation Rate = 
  DIVIDE(
      COUNTROWS(FILTER('rideBookings', 'rideBookings'[Booking Status] IN {"Cancelled by Customer", "Cancelled by Driver"})),
      COUNTROWS('rideBookings'),
      0
  )
  ```

### Calculated Columns
1. **Revenue per KM** (`Revenue_per_KM`):
   ```dax
   Revenue_per_KM = DIVIDE('rideBookings'[Booking Value], 'rideBookings'[Ride Distance], 0)
   ```
2. **Is Peak Hour** (`Is_Peak_Hour`):
   Identifies rush hours (e.g., 08:00–11:00 and 17:00–21:00) to help analyze peak-demand pricing and cancellations.
3. **Day Part** (`Day_Part`):
   Segments ride times into *Morning*, *Afternoon*, *Evening*, and *Night*.
4. **Customer Segment** (`Customer_Segment`):
   Categorizes customer booking behaviors based on ride frequency and value.
5. **Driver Performance Category** (`Driver_Performance_Category`):
   Groups drivers into rating brackets (e.g., *Excellent*, *Average*, *Needs Improvement*) based on their average `Driver Ratings`.
6. **Distance Category** (`Distance_Category`):
   Segments rides into *Short*, *Medium*, and *Long Distance* to analyze ride distributions.

---

## 📈 Dashboard Layout & Insights

The Power BI report contains 5 primary focus sheets:

### 1. Overall Dashboard (Homepage)
* **Focus**: High-level KPIs (Total Revenue, Bookings, Completion Rate, Cancellation Rate) and month-over-month trends.
* **Key Insight**: While revenue is steady, the 62% ride completion rate indicates significant leakage in booking conversions.

### 2. Vehicle Type Analysis
* **Focus**: Performance breakdown by vehicle class (Auto, Bike, Go Mini, Go Sedan, Premier Sedan, eBike, Uber XL).
* **Key Insight**: **Autos** represent the highest volume of bookings (37,419), but **Sedans** generate a higher average booking value per trip, highlighting a margin-optimization opportunity.

### 3. Revenue Analysis
* **Focus**: Distributing booking values across distance categories, payment methods (UPI, Cash, Cards), and day parts.
* **Key Insight**: Digital payments (UPI/Wallets) represent the majority of transactions, but cash remains a significant method for late-night rides.

### 4. Cancellation Analysis
* **Focus**: Analyzing reasons for cancellations by both drivers (e.g., "Personal/car issues", "More than permitted people") and customers (e.g., "Driver not moving", "Driver asked to cancel").
* **Key Insight**: Driver cancellations (18%) are more than double customer cancellations (7%). The dominant customer cancellation reason is "Driver is not moving towards pickup location."

### 5. Ratings Dashboard
* **Focus**: Distribution of driver and customer ratings across locations and vehicle types.
* **Key Insight**: Driver ratings average lower (4.23) than customer ratings (4.40), showing service delivery gaps in specific vehicle classes (like eBikes).

---

## 🚀 Key Recommendations for Stakeholders

1. **Reduce Driver Cancellations (18%)**: Implement a driver penalty/incentive system for high cancellation rates and introduce "passenger-count confirmations" before dispatch to mitigate the "More than permitted people" cancellation reason.
2. **Address "Driver Not Moving" Issue**: Optimize the matching algorithm to ensure drivers are within a closer radius, reducing the wait times that prompt customers to cancel.
3. **Incentivize Peak-Hour Supply**: Reallocate vehicle fleets during peak hours (identified by `Is_Peak_Hour`) to reduce the 7% "No Driver Found" occurrences.

---

## 💻 How to View this Project

1. **Interactive View**: Open [tf.pdf](tf.pdf) directly in your browser on GitHub to view all dashboard sheets without downloading any tools.
2. **Open in Power BI**: Clone this repository and open [tf.pbix](tf.pbix) in **Power BI Desktop** to inspect the data model, DAX measures, and interactions:
   ```bash
   git clone https://github.com/YOUR_USERNAME/Riding-Analysis.git
   ```
3. **Raw Data**: Inspect the raw transactional dataset in [rideBookings.csv](rideBookings.csv).
