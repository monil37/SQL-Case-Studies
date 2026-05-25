# ✈️ Flight Data Analysis using SQL

## 📌 Project Overview
This project is an end-to-end SQL case study focused on analyzing flight operations, passenger booking behavior, and airline revenue. **Tasks performed** include designing a normalized relational database schema, populating sample data, and executing complex SQL queries (utilizing CTEs, Window Functions, Advanced Joins, and Aggregations) to extract actionable business insights.

## 🗃️ Database Schema
The relational database consists of 5 interconnected tables:
1. **Airports**: Details of the airports including location and country.
2. **Airlines**: Details about the operating airlines.
3. **Flights**: Flight schedules detailing origin, destination, and timings.
4. **Passengers**: Passenger details including date of birth and frequent flyer status.
5. **Tickets**: Ticket sales, linking passengers to flights and tracking ticket prices.

**<p align="center">Database ER Diagram </p>**
![Database ER Diagram](./database_diagram.png)
<br>

## 🛠️ Skills & SQL Concepts Demonstrated
- **Data Definition & Manipulation (DDL/DML):** `CREATE TABLE`, `INSERT INTO`, Primary/Foreign Keys.
- **Joins:** `INNER JOIN` to connect multiple entities (Flights, Airports, Tickets, etc.).
- **Aggregations:** `COUNT()`, `SUM()`, `MIN()`, `MAX()`, `GROUP BY`.
- **Window Functions:** `RANK() OVER (PARTITION BY ... ORDER BY ...)` to find top-ranking records per group.
- **Common Table Expressions (CTEs):** `WITH` clauses to simplify complex multi-step queries.
- **Date & Time Manipulation:** `TIMESTAMPDIFF()` for duration calculations.
- **Conditional Logic:** `CASE WHEN` statements to categorize data.

## 📂 Project Structure
- `Flights_InsertData.sql` - SQL script to construct the tables and populate them with case study data.
- `Flights_SQLScript.sql` - Contains 10 analytical SQL queries solving specific business questions.
- `database_diagram.png` - Main ER diagram displaying table relationships.
- `Query_Output/` - Directory containing screenshot outputs of the executed queries.

## 🚀 Getting Started (Initial Setup)
To run this project locally on your MySQL Server, follow these steps:

1. **Open your SQL client** (e.g., MySQL Workbench, DBeaver, or terminal).
2. **Create a new database** for the project:
   ```sql
   CREATE DATABASE FlightData;
   ```
3. **Use the newly created database**:
   ```sql
   USE FlightData;
   ```
4. **Run the data generation script:** Execute the contents of `Flights_InsertData.sql` to create the schema and populate the dummy data.
5. **Run the analysis:** Execute the queries inside `Flights_SQLScript.sql` to see the answers to the business questions below.

## 📊 Tasks Performed & Query Outputs
Below are the 10 analytical tasks performed in this project, answering specific business questions using advanced SQL techniques. Each query's corresponding output from the `Query_Output/` directory is also included.

### 1. Busiest Airport
**Task:** Find the busiest airport based on the number of departing flights using `JOIN`, `GROUP BY`, and `ORDER BY`.
![Q1 Output](./Query_Output/Q1.png)

### 2. Ticket Sales per Airline
**Task:** Calculate the total number of tickets sold per airline to evaluate airline popularity.
![Q2 Output](./Query_Output/Q2.png)

### 3. Route Analysis
**Task:** List all flights operated by "IndiGo" along with their origin and destination airport names by joining multiple tables.
![Q3 Output](./Query_Output/Q3.png)

### 4. Top Airlines per Airport
**Task:** Identify the top airline by the number of departing flights for each airport utilizing Window Functions (`RANK() OVER`).
![Q4 Output](./Query_Output/Q4.png)

### 5. Flight Duration Categorization
**Task:** Calculate flight duration in hours using `TIMESTAMPDIFF` and categorize them as Short (<2h), Medium (2-5h), or Long (>5h) using conditional `CASE WHEN` logic.
![Q5 Output](./Query_Output/Q5.png)

### 6. Passenger Flight History
**Task:** Track passenger behavior by showing each passenger's first and last flight dates, and calculating their total flight count using Common Table Expressions (CTEs).
![Q6 Output](./Query_Output/Q6.png)

### 7. Premium Routes
**Task:** Find the highest-priced ticket sold for each specific flight route (Origin -> Destination).
![Q7 Output](./Query_Output/Q7.png)

### 8. Loyalty Program Spending
**Task:** Identify the highest-spending passenger within each Frequent Flyer Status group to analyze the value of loyalty tiers.
![Q8 Output](./Query_Output/Q8.png)

### 9. Airline Revenue Ranking
**Task:** Calculate total revenue and tickets sold per airline, and rank them based on revenue generation.
![Q9 Output](./Query_Output/Q9.png)

### 10. Customer Loyalty
**Task:** Identify the most frequently used airline for each individual passenger. If there's a tie, output all airlines that match the highest usage.
![Q10 Output](./Query_Output/Q10.png)

---

**Thank you and happy learning!**

