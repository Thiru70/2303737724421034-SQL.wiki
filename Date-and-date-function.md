CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL);

insert into orders(customer_id, order_date,total_amount) values (101,"2024-10-30",500),(102,"2024-10-30",390),(103,"2024-10-31",230);
select * from orders;

![1000037978](https://github.com/user-attachments/assets/6f42e48f-7c2d-4c5c-8a07-438e5a3769e9)
# Explanation 
1.DATE is a data type used for stores date values (year, month, day).



