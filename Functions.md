CREATE TABLE categories (
    category_id INT AUTO_INCREMENT PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL
);

CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    quantity INT NOT NULL,
    category_id INT,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
INSERT INTO categories (category_name) VALUES
('Stationary'),
('Electronics'),
('Furniture');

INSERT INTO products (product_name, price, quantity, category_id) VALUES
('Pen', 1.50, 100, 1),
('Pencil', 0.75, 150, 1),
('Notebook', 2.50, 200, 1),
('Headphones', 50.00, 30, 2),
('Charger', 20.00, 25, 2),
('Desk', 150.00, 10, 3),
('Chair', 85.00, 15, 3);
select * from categories;
select * from products;

![1000037987](https://github.com/user-attachments/assets/1aa942a6-9df6-4a48-b7bb-560d3ab6c666)

# Aggregate functions 
## Count
 SELECT COUNT(*) AS total_products FROM products;

![1000037990](https://github.com/user-attachments/assets/923616dd-10d4-470c-892c-6780b222942f)

## Sum
 SELECT SUM(quantity) AS total_quantity FROM products;

![1000037993](https://github.com/user-attachments/assets/60f83a3a-bc15-4cad-8754-678c3f5c95bf)

## Avg
 SELECT AVG(price) AS average_price FROM products;

![1000037996](https://github.com/user-attachments/assets/75ffe322-eda1-4a9b-b6a8-8453b0418059)

## Max
 SELECT MAX(price) AS max_price FROM products;

![1000037999](https://github.com/user-attachments/assets/d8344e00-49a6-4ad6-aec3-6d759064e776)

## Min
 SELECT MIN(price) AS min_price FROM products;

![1000038002](https://github.com/user-attachments/assets/ae14e7cf-ef6f-421f-ae42-f50cda94b94e)

## Concat
 SELECT CONCAT(product_name, ' - $', price) AS product_info FROM products;

![1000038005](https://github.com/user-attachments/assets/854421cf-cf64-450f-bedd-f4494b6c2daa)

## Upper
 SELECT UPPER(product_name) AS upper_product_name FROM products;

![1000038008](https://github.com/user-attachments/assets/1a9e36a7-7dc6-4ea9-ac4a-137e31f20119)

# Explanation 

1. COUNT: Counts the total number of products.
2. SUM: Calculates the total quantity of products.
3. AVG: Finds the average price of all products.
4. MAX: Gets the maximum price of all products.
5. MIN: Finds the minimum price of all products.
6. CONCAT: Concatenates product names with their prices.
7. UPPER: Converts product names to uppercase.
