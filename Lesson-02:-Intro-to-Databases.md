## W3 School

We'll be playing with the live database available here:

http://www.w3schools.com/sql/trysql.asp?filename=trysql_select_all

## SQL Questions

Let's walk through a few examples:

1) Retrieve all Customers from Madrid

    SELECT * FROM Customers WHERE City='Madrid'

2) What is the most common city for customers?

    SELECT City, COUNT(*) FROM Customers GROUP BY City ORDER BY COUNT(*) DESC

3) What category has the most products?

    SELECT CategoryName, COUNT(*) FROM Categories
    JOIN Products on (Categories.CategoryID = Products.CategoryID)
    GROUP BY CategoryName
    ORDER BY COUNT(*) DESC

## Classwork

1. What customers are from the UK
2. What is the name of the customer who has the most orders?
3. What supplier has the highest average product price?
4. What category has the most orders?
5. What employee made the most sales (by number of sales)?
6. What employee made the most sales (by value of sales)?
7. What Employees have BS degrees? (Hint: Look at LIKE operator)
8. What supplier has the highest average product price *assuming they have at least 2 products* (Hint: Look at the HAVING operator)

Submit these SQL queries as a .sql file to Google Drive, using SQL comments to have the question referring to each:

    -- What customers are from the UK?
    SELECT * FROM Customers WHERE Country = 'UK'

    -- What is the name of the customer who has the most orders?

# Resources

[SQL Joins Visualized](http://www.codinghorror.com/blog/2007/10/a-visual-explanation-of-sql-joins.html)

[Comparison of NoSQL systems](http://kkovacs.eu/cassandra-vs-mongodb-vs-couchdb-vs-redis)