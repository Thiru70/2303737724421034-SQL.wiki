![1000038043](https://github.com/user-attachments/assets/25f9c9b2-bf5d-49a3-9c63-b7c10c2776c5)

# Where 
SELECT * FROM products
WHERE price > 20;

![1000038073](https://github.com/user-attachments/assets/e5c93168-ae46-446f-add1-815fe490b864)

# And
SELECT * FROM products
WHERE category_id = (SELECT category_id FROM categories WHERE category_name = 'Electronics')
AND quantity > 20;

![1000038076](https://github.com/user-attachments/assets/3102166f-1342-49d7-a3e8-2841181d14f2)

# Or
SELECT * FROM products
WHERE category_id = (SELECT category_id FROM categories WHERE category_name = 'Stationary')
OR price < 5;

![1000038079](https://github.com/user-attachments/assets/97ccf101-1bce-4101-99c5-4e2d67bede18)

# In
SELECT * FROM products
WHERE category_id IN (
    SELECT category_id FROM categories WHERE category_name IN ('Stationary', 'Furniture')
);

![1000038082](https://github.com/user-attachments/assets/e0d05f47-08b3-429e-be82-4b3fd90d582b)

# Not in
SELECT * FROM products
WHERE category_id NOT IN (
    SELECT category_id FROM categories WHERE category_name = 'Electronics'
);

![1000038085](https://github.com/user-attachments/assets/49c664bf-9028-4474-be32-a023cd95a4b6)

# Like
SELECT * FROM products
WHERE product_name LIKE '%Pen%';

![1000038088](https://github.com/user-attachments/assets/9912e59d-ba8b-4de0-96aa-38e883c4c3cc)

# Update
UPDATE products
SET price = 90
WHERE product_name = 'Chair';

![1000038091](https://github.com/user-attachments/assets/2c897168-e579-430e-9c81-fba716af6a77)
# Explanation 
1. WHERE Clause:Filters records based on conditions.
2. AND Operator:Requires all specified conditions to be true.
3. OR Operator:Requires at least one of the specified conditions to be true.
4. IN Clause:Checks if a value is in a list of values.
5. NOT IN Clause:Excludes records that match any value in a list.
6. LIKE Operator:Searches for a pattern in text.
7. UPDATE Statement:Changes existing records in a table.