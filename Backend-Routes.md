## HTML
GET / StaticPagesController#root

## API Endpoints
### users
- GET /api/users/:id -return users's transactions
- POST /api/users -create new user
### products
- GET /api/products/search+term -return list of products based on the search
- GET /api/products/:id -return a specific product
### categories
- GET /api/categories/name/products -return list of products for that category
### comments
- POST /api/comments/:id -submit a comment
- DELETE /api/comments/:id - delete a comment
- PATCH /api/comments/:id - edit a comment
### cart_items
- POST api/cart_items/:id -add to cart
- PATCH api/cart_items/:id -update cart items
- DELETE api/cart_items/:id -delete an item from cart