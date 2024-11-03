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

![1000037987](https://github.com/user-attachments/assets/c59c1dda-5aaf-464a-9bcd-7424fd763f22)

# Inner join
SELECT 
    p.product_id, 
    p.product_name, 
    c.category_name 
FROM 
    products p
INNER JOIN 
    categories c ON p.category_id = c.category_id;
    
![1000038027](https://github.com/user-attachments/assets/08df1b2e-668b-42e7-acd0-e3982414cc7e)

# Left join
SELECT 
    p.product_id, 
    p.product_name, 
    c.category_name 
FROM 
    products p
LEFT JOIN 
    categories c ON p.category_id = c.category_id;

![1000038030](https://github.com/user-attachments/assets/0a3ef87c-c352-40bb-a8a2-80b7d3afcec9)

# Right join
SELECT 
    p.product_id, 
    p.product_name, 
    c.category_name 
FROM 
    products p
RIGHT JOIN 
    categories c ON p.category_id = c.category_id;

![1000038032](https://github.com/user-attachments/assets/c24e7fc6-79bf-4b83-b9f9-b064a52ea048)

# Explanation 
1.INNER JOIN: Only returns rows with matching records in both tables.

2.LEFT JOIN: Returns all records from the left table and matched records from the right, showing NULL where there’s no match.

3.RIGHT JOIN: Returns all records from the right table and matched records from the left, showing NULL where there’s no match.
