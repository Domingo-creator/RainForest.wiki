## HTML
GET / StaticPagesController#root

## API Endpoints
### `users`
- `GET /api/users/:id` - Return users's information
- `POST /api/users` - Create new user
### `products`
- `GET /api/products/:searchTerm` - Return search results
- `GET /api/products/:id` -Return product with corresponding id
### `categories`
- `GET /api/categories/` - Return list of products categories
### `comments`
- `POST /api/comments/:id` - Submit a review
- `DELETE /api/comments/:id` - Delete a review
- `PATCH /api/comments/:id` - Edit a review
### `cart_items`
- `POST api/cart_items/:id` - Add item to cart
- `PATCH api/cart_items/:id` - Update cart item 
- `DELETE api/cart_items/:id` - Remove cart item 