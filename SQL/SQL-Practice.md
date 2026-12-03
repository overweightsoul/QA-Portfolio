# SQL Practice

**Topic:** Basic SQL queries  
**Purpose:** Practice retrieving, filtering, sorting, grouping and combining data.

## Example database structure

The examples use two tables.

**Customers**

| CustomerID | CustomerName | City |
|---:|---|---|
| 1 | John Smith | Berlin |
| 2 | Anna Brown | Hamburg |
| 3 | Peter Miller | Berlin |

**Orders**

| OrderID | CustomerID | Amount |
|---:|---:|---:|
| 101 | 1 | 150 |
| 102 | 2 | 250 |
| 103 | 1 | 300 |
| 104 | 3 | 100 |

## 1. SELECT

The SELECT statement retrieves data from a table.

Retrieve all columns:

```sql
SELECT *
FROM Customers;
```

Retrieve specific columns:

```sql
SELECT CustomerName, City
FROM Customers;
```

## 2. WHERE

The WHERE clause filters records based on a condition.

Find customers from Berlin:

```sql
SELECT *
FROM Customers
WHERE City = 'Berlin';
```

Find orders with an amount greater than 150:

```sql
SELECT *
FROM Orders
WHERE Amount > 150;
```

## 3. ORDER BY

The ORDER BY clause sorts query results.

Sort orders by amount in ascending order:

```sql
SELECT *
FROM Orders
ORDER BY Amount ASC;
```

Sort orders by amount in descending order:

```sql
SELECT *
FROM Orders
ORDER BY Amount DESC;
```

## 4. GROUP BY

The GROUP BY clause groups rows with the same values.

Count orders for each customer:

```sql
SELECT CustomerID, COUNT(*) AS OrderCount
FROM Orders
GROUP BY CustomerID;
```

Calculate the total order amount for each customer:

```sql
SELECT CustomerID, SUM(Amount) AS TotalAmount
FROM Orders
GROUP BY CustomerID;
```

## 5. MIN() and MAX()

MIN() returns the smallest value in a column.

```sql
SELECT MIN(Amount) AS MinimumAmount
FROM Orders;
```

MAX() returns the largest value in a column.

```sql
SELECT MAX(Amount) AS MaximumAmount
FROM Orders;
```

## 6. JOIN

JOIN combines related data from multiple tables.

Retrieve customer names together with their order IDs and amounts:

```sql
SELECT Customers.CustomerName, Orders.OrderID, Orders.Amount
FROM Customers
JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```

## Summary

- SELECT — retrieves data from a table.
- WHERE — filters records.
- ORDER BY — sorts records.
- GROUP BY — groups records.
- MIN() — returns the minimum value.
- MAX() — returns the maximum value.
- JOIN — combines related data from multiple tables.

**Note:** The tables and data in this document are illustrative examples for SQL practice.
