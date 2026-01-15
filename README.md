# sql-sales-analysis
/* ============================================================
   Project: Sales Management Database Analysis
   Database: SQL Server
   Author: Abdulwarith Olawepo
   Description:
   A simple sales database used to analyze revenue, customers,
   and product performance using T-SQL.
   ============================================================ */

---------------------------------------------------------------
-- 1. CREATE DATABASE
---------------------------------------------------------------
CREATE DATABASE SalesDB;
GO

USE SalesDB;
GO

---------------------------------------------------------------
-- 2. CREATE TABLES
---------------------------------------------------------------

CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    city VARCHAR(50)
);

CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    price DECIMAL(10,2)
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

CREATE TABLE Order_Items (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);

---------------------------------------------------------------
-- 3. INSERT SAMPLE DATA
---------------------------------------------------------------

INSERT INTO Customers VALUES
(1, 'John Doe', 'Lagos'),
(2, 'Jane Smith', 'Abuja'),
(3, 'Michael Brown', 'Ibadan'),
(4, 'Sarah Johnson', 'Port Harcourt');

INSERT INTO Products VALUES
(1, 'Laptop', 850000.00),
(2, 'Smartphone', 450000.00),
(3, 'Tablet', 300000.00),
(4, 'Headphones', 75000.00);

INSERT INTO Orders VALUES
(1, 1, '2024-01-10'),
(2, 2, '2024-02-15'),
(3, 1, '2024-03-05'),
(4, 3, '2024-03-20');

INSERT INTO Order_Items VALUES
(1, 1, 1, 1),
(2, 1, 4, 2),
(3, 2, 2, 1),
(4, 3, 3, 1),
(5, 3, 4, 1),
(6, 4, 2, 2);

---------------------------------------------------------------
-- 4. ANALYTICAL QUERIES
---------------------------------------------------------------

-- 4.1 Total Sales Revenue
SELECT 
    SUM(oi.quantity * p.price) AS total_revenue
FROM Order_Items oi
JOIN Products p ON oi.product_id = p.product_id;


-- 4.2 Revenue by Product
SELECT 
    p.product_name,
    SUM(oi.quantity * p.price) AS revenue
FROM Order_Items oi
JOIN Products p ON oi.product_id = p.product_id
GROUP BY p.product_name
ORDER BY revenue DESC;


-- 4.3 Top 5 Customers by Spending
SELECT TOP 5
    c.customer_name,
    SUM(oi.quantity * p.price) AS total_spent
FROM Customers c
JOIN Orders o ON c.customer_id = o.customer_id
JOIN Order_Items oi ON o.order_id = oi.order_id
JOIN Products p ON oi.product_id = p.product_id
GROUP BY c.customer_name
ORDER BY total_spent DESC;


-- 4.4 Monthly Sales Trend
SELECT 
    FORMAT(o.order_date, 'yyyy-MM') AS sales_month,
    SUM(oi.quantity * p.price) AS monthly_revenue
FROM Orders o
JOIN Order_Items oi ON o.order_id = oi.order_id
JOIN Products p ON oi.product_id = p.product_id
GROUP BY FORMAT(o.order_date, 'yyyy-MM')
ORDER BY sales_month;


-- 4.5 Customers Who Never Placed an Order
SELECT 
    c.customer_name
FROM Customers c
LEFT JOIN Orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;


-- 4.6 Best-Selling Product by Quantity
SELECT TOP 1
    p.product_name,
    SUM(oi.quantity) AS total_quantity_sold
FROM Order_Items oi
JOIN Products p ON oi.product_id = p.product_id
GROUP BY p.product_name
ORDER BY total_quantity_sold DESC;

---------------------------------------------------------------
-- END OF SCRIPT
---------------------------------------------------------------
