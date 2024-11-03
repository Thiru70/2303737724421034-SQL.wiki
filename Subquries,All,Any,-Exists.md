# All
SELECT product_name
FROM products
WHERE price > ALL (
    SELECT price 
    FROM products 
    WHERE category_id = (SELECT category_id FROM categories WHERE category_name = 'Stationary')
);

![1000038034](https://github.com/user-attachments/assets/b2ffd509-8de3-4eec-a0f3-4dd82ea4f1f3)

# Any
SELECT product_name
FROM products
WHERE price > ANY (
    SELECT price 
    FROM products 
    WHERE category_id = (SELECT category_id FROM categories WHERE category_name = 'Electronics')
);

![1000038037](https://github.com/user-attachments/assets/1535f590-58e2-4f14-8bf3-b4dc0a3d70a5)

# Exists
SELECT category_name
FROM categories c
WHERE EXISTS (
    SELECT 1 
    FROM products p 
    WHERE p.category_id = c.category_id
);

![1000038040](https://github.com/user-attachments/assets/c9d5946d-1bf1-47bd-a0ab-835ea2a78db2)

# Explanation 
1.ALL: Used for comparisons with all values in a set.

2.ANY: Used for comparisons with any value in a set.

3.EXISTS: Checks if a subquery returns any rows.

