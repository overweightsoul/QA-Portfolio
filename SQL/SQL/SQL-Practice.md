# SQL Practice

**Topic:** Basic SQL queries  
**Purpose:** Practice retrieving, filtering, sorting, grouping and combining data.

## Example database structure

The examples use two tables:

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

Filter customers by city:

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

Find the smallest order amount:

```sql
SELECT MIN(Amount) AS MinimumAmount
FROM Orders;
```

Find the largest order amount:

```sql
SELECT MAX(Amount) AS MaximumAmount
FROM Orders;
```

## 6. JOIN

Combine customer information with their orders:

```sql
SELECT Customers.CustomerName, Orders.OrderID, Orders.Amount
FROM Customers
JOIN Orders
ON Customers.CustomerID = Orders.CustomerID;
```

## Summary

Practiced basic SQL concepts:

- SELECT — retrieve data
- WHERE — filter records
- ORDER BY — sort records
- GROUP BY — group records
- MIN() — find the minimum value
- MAX() — find the maximum value
- JOIN — combine data from multiple tables

**Note:** The tables and data in this document are illustrative examples for SQL practice.
