## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/users` - return user information
### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout
### `product`
* `GET /api/products` - returns product listing
* `GET /api/products/:id` - returns specific product
### `shopping cart`
* `GET /api/users/shopping_cart` -returns user's shopping cart
* `POST /api/users/shopping_cart` -creates user's shopping cart
* `UPDATE /api/users/shopping_cart` - modifies user's shopping cart to add items
* `DELETE /api/users/:product_id` - remove items from shopping cart


