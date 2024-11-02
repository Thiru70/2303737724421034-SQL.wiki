CREATE TABLE products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    quantity INT NOT NULL);

insert into products(name,price, quantity) values ("Pen",50,100),("Pencil",10,150),("Marker",25,75);
select * from products;

![1000037975](https://github.com/user-attachments/assets/d163e2eb-630c-4d3b-ba3f-cd1f1997f805)
# Explanation 
1. Create table : creating table named products with columns product_id,name,price, quantity
2. Insert into: inserting values into the table
3. Select * from products: retrieves and displays all records in the table 
