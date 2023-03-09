# `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `has_many cart_Items`
+ `has_many reviews`



# `products`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `name`           | string    | not null              |
| `price`          | float     | not null              |
| `category`       | string    | not null              |
| `body`           | text      |                       |
| `description`    | text      |                       |
| `product_detail` | text      |                       |
| `created_at`     | datetime  | not null              |
| `update_at`      | datatime  | not null              |

+ `has_many cart_items`
+ `has_many reviews`


# `reviews`
| column name   | data type | details                                |
|---------------|-----------|----------------------------------------|
| `id`          | integer   | not null, primary key, indexed, unique |
| `user_id`     | integer   | not null, foreign key, indexed         |
| `product_id`  | integer   | not null, foreign key, indexed         |
| `rating`      | integer   | not null                               |
| `body`        | text      |                                        |
| `create_at`   | datetime  | not null                               |
| `updated_at`  | datetime  | not null                               |

+ `belongs_to user`
+ `belongs_to product`
+ foreign key `user_id` references `users` table
+ foreign key `product_id` references `products` table

# `cart_items`
| column name      | data type | details                                |
|------------------|-----------|----------------------------------------|
| `id`             | integer   | not null, primary key, indexed, unique |
| `user_id`        | integer   | not null, foreign key, indexed         |
| `product_id`     | integer   | not null, foreign key, indexed         |
| `quantity`       | integer   |                                        |
| `saved_for_later`| boolean   |                                        | 

+ `belongs_to user`
+ `belongs_to product`
+ foreign key `user_id` references `users` table
+ foreign key `product_id` references `product` table

# `prev_purchases`
| column name      | data type | details                                |
|------------------|-----------|----------------------------------------|
| `id`             | integer   | not null, primary key, indexed, unique |
| `user_id`        | integer   | not null, foreign key, indexed         |
| `product_id`     | integer   | not null, foreign key, indexed         |
| `quantity`       | integer   |                                        |
| `unit_price`     | float     |                                        |
| `order_number`.  | integer   | not null, indexed                      |

+ `belongs_to user`
+ `belongs_to product`
+ foreign key `user_id` references `users` table
+ foreign key `product_id` references `product` table
