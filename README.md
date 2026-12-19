# movie-booking-sql-analysis
SQL analysis of a movie ticket booking platform: revenue, occupancy, customer retention and booking trends.
# 🎬 Movie Booking Platform – SQL Analysis

A SQL project that analyses data from a movie ticket booking platform to answer real business questions about **revenue, ticket sales, theatre occupancy, customer behaviour and booking trends**.

## 📌 Project Overview

Movie booking platforms collect a large amount of data every day: who books, which movie, which theatre, when, and how they pay. This project uses SQL to turn that raw booking data into clear insights that a business team could act on.

The analysis covers **24 business questions**, starting with simple KPIs and building up to full dashboard-style summary queries.

## 🗂️ Dataset / Tables

| Table | Description |
|-------|-------------|
| `bookings` | Each booking: customer, movie, theatre, show date and time, seats booked, ticket amount, payment method, booking status |
| `movies` | Movie details: name, genre, language |
| `theatres` | Theatre details: name, city, total seating capacity |
| `customers` | Customer details: ID and name |

## ❓ Business Questions Answered

**Core KPIs**
1. Total bookings
2. Total tickets sold
3. Total revenue
4. Average ticket price
5. Average booking value
6. Booking cancellation rate
7. Seat occupancy rate

**Revenue Analysis**
8. Revenue by movie
9. Revenue by theatre
10. Revenue by city
11. Revenue by movie language
12. Monthly revenue trend

**Popularity & Timing**
11. Most popular movie
12. Most popular genre
13. Busiest days of the week
14. Peak show timings
15. Weekend vs weekday bookings

**Customer Insights**
16. Payment method distribution
17. Customer retention rate
18. Number of repeat customers
19. Top 10 spending customers

**Operations & Dashboards**
20. Theatre utilization
21. Movie performance dashboard
22. Executive booking dashboard

## 🛠️ SQL Concepts Used

- Aggregate functions: `COUNT`, `SUM`, `AVG`, `ROUND`
- `JOIN`s across multiple tables
- `GROUP BY`, `HAVING`, `ORDER BY`, `TOP`
- `CASE WHEN` for conditional logic
- Common Table Expressions (`WITH`)
- Subqueries
- Date functions: `DATEPART`, `DATENAME`, `FORMAT`
- Safe division with `NULLIF`

## 🧰 Tools

- **Microsoft SQL Server** (T-SQL)
- SQL Server Management Studio (SSMS)

## 📊 Key Insights

> _Add your findings here after running the queries, for example:_
> - The top movie earned ___% of total revenue.
> - ___ was the highest-revenue city.
> - The cancellation rate was ___%.
> - Weekend bookings were ___% higher than weekday bookings.
> - ___% of customers came back to book again.

## ▶️ How to Use

1. Create the four tables (`bookings`, `movies`, `theatres`, `customers`) in SQL Server and load the data.
2. Open `movie_booking_analysis.sql` in SSMS.
3. Run each query one by one. Each one is numbered and labelled with the business question it answers.

## 👤 Author
Yashni Mudaliar

[LinkedIn](www.linkedin.com/in/yashni-mudaliar-)
