CREATE TABLE products ( product_id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(100) NOT NULL, price DECIMAL(10, 2) NOT NULL, quantity INT NOT NULL);

insert into products(name,price, quantity) values ("Pen",50,100),("Pencil",10,150),("Marker",25,75),("Headphones",750,30),("Charger",1500,25),("Battery",1500,20); select * from products;

ALTER TABLE products ADD category VARCHAR(100) default null;
UPDATE products SET category = 'Stationary' WHERE name IN ('Pen', 'Pencil', 'Marker');
UPDATE products SET category = 'Electronics' WHERE name IN ('Headphones', 'Charger', 'Battery');
select * from products;

![1000037985](https://github.com/user-attachments/assets/95aab20a-c5b6-4652-b2cf-ad7e45cdf3b6)


# Distinct
SELECT DISTINCT category FROM products; 

![1000037981](https://github.com/user-attachments/assets/bcca802b-114a-492c-8dd0-cc1ed3122e8e)

# Order by
SELECT * FROM products ORDER BY category ASC;

![1000037983](https://github.com/user-attachments/assets/e24b90c2-e6c2-4080-8262-f47de03b5bd9)

# Explanation 
1.DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.

