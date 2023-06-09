# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
  
## `products`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `name`               | string    | not null                       |
| `brand`              | string    | not null                       |
| `description`        | text      | not null                       |
| `price`              | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `has_many products`


## `cart_items`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `product_id`         | integer   | not null                       |
| `user_id`            | bigint    | not null                       |
| `price`              | integer   | not null                       |
| `quantity`           | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `belongs_to product`
+ `belongs_to user`
+ `user_id` references `users`  
+ `product_id` references `products`
  
## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `product_id`      | integer   | not null, indexed, foreign key |         
| `rating`          | integer   | not null                       |
| `comment`         | text      | not null                       |    
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `product_id` references `products`
+ index on `[:product_id, :user_id], unique: true`
+ `belongs_to product`
+ `belongs_to user`