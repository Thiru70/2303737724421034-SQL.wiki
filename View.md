![1000038043](https://github.com/user-attachments/assets/f341dee8-9c27-4c10-8782-817410370a04)

# View
CREATE VIEW product_price_view AS
SELECT 
    product_name, 
    price 
FROM 
    products;
SELECT * FROM product_price_view;

![1000038042](https://github.com/user-attachments/assets/6d9da833-e166-43b9-9698-6b9126bece2e)

# Explanation 
 A view in SQL is a virtual table that provides a way to represent the result of a query as a table. It can be used to simplify complex queries and enhance security by restricting access to specific data.