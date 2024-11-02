CREATE TABLE categories ( category_id INT AUTO_INCREMENT PRIMARY KEY, category_name VARCHAR(100) NOT NULL );

CREATE TABLE products ( product_id INT AUTO_INCREMENT PRIMARY KEY, product_name VARCHAR(100) NOT NULL, price DECIMAL(10, 2) NOT NULL, quantity INT NOT NULL, category_id INT, FOREIGN KEY (category_id) REFERENCES categories(category_id) ); INSERT INTO categories (category_name) VALUES ('Stationary'), ('Electronics'), ('Furniture');

INSERT INTO products (product_name, price, quantity, category_id) VALUES ('Pen', 1.50, 100, 1), ('Pencil', 0.75, 150, 1), ('Notebook', 2.50, 200, 1), ('Headphones', 50.00, 30, 2), ('Charger', 20.00, 25, 2), ('Desk', 150.00, 10, 3), ('Chair', 85.00, 15, 3); select * from categories; select * from products;

![1000037987](https://github.com/user-attachments/assets/aacc48d2-3d73-4de7-9fe6-fda95b2af73a)

# Group by
 SELECT category_id, SUM(quantity) AS total_quantity
FROM products
GROUP BY category_id;

![1000038011](https://github.com/user-attachments/assets/049a0585-23e0-45d6-a901-65f559a2e8ab)

# Having 
 SELECT category_id, SUM(quantity) AS total_quantity
FROM products
GROUP BY category_id
HAVING total_quantity > 50;

![1000038014](https://github.com/user-attachments/assets/69b1d0bd-1b37-4f15-b47c-3340fbe2a578)

# Explanation 
1.GROUP BY: Used to aggregate data based on one or more columns.

2.HAVING: Used to filter the results of aggregate functions after grouping.