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

![1000037987](https://github.com/user-attachments/assets/b62cb94d-fda1-4555-8e92-8d9f8e5e5171)

# Foreign key
  A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.