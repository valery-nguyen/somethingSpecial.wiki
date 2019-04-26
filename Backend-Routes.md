# Backend Routes
## HTML
* `GET / static_pages#root`

## API Endpoints
### `users`
* `GET /api/users` - return all user information for the logged in user
* `POST /api/users` - sign up
* `PATCH /api/users` - update the user information
* `PUT /api/users` - update the user information
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `products`
* `GET /api/products` - return all products
* `GET /api/products/:id` - return product
### `cart_items`
* `GET /api/cart_items` - return all items in cart
* `POST /api/cart_items` - add item to cart
* `PATCH /api/cart_items/:id` - update item quantity in cart
* `PUT /api/cart_items/:id` - update item quantity in cart
* `DELETE /api/cart_items/:id` - remove item from cart
### `searches`
* `GET /api/searches` - return an index of all product titles (for search bar's auto-complete functionality)
### `search_products`
* `GET /api/search_products` - return all products resulting from search query
### `categories`
* `GET /api/categories/:id` - return products filtered by category
### `reviews`
* `POST /api/reviews` - add a review
* `GET /api/reviews/:id` - show all reviews for a specific product
### `wishes`
* `GET /api/wishes` - show all products in the current user's wish list
* `POST /api/wishes` - add a product to the current user's wish list
* `DELETE /api/wishes/:id` - remove a product from the current user's wish list