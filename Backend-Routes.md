# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the current user information
+ `POST /api/users` - sign up

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - returns list of products
+ `GET /api/products/:id` - returns specific product information 

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by data/params)
+ `GET /api/reviews/:id` - returns review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `cart items`
+ `GET /api/cart_items` - returns current user's cart items
+ `POST /api/cart_items` - adds item to cart
+ `PATCH /api/cart_items/:id` - edit quantity
+ `DELETE /api/cart_items/:id` - remove an item
