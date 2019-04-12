# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed comments and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `products`
* `GET /api/products` - returns relevant products (filtered by data/params)
* `GET /api/products/:id` - returns product
* `POST /api/products` - creates a product (only for site admins)
* `PATCH /api/products/:id` - edit a product (only for site admins)
* `DELETE /api/products/:id` - remove a product (only for site admins)
### `comments`
* `POST /api/products/:products_id/comments` - add a comment
* `DELETE /api/products/:products_id/comments` - remove a comment (only for site admins)
### `favorite`
* `POST /api/products/:product_id/favorites` - favorite a product
* `DELETE /api/products/:product_id/favorites` - unfavorite a product