##  HTML
* `GET /` `StaticPagesController#root`
##  API Endpoints
###  `users`
* `GET /api/users` - returns user information`
* `PATCH /api/users/:id` - updates user information 
* `POST /api/users` - sign up
###  `addresses`
* `GET /api/addresses/:user_id` - returns an specific address
* `POST /api/addresses/:user_id` - creates an address for a user
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `menu_items`
* `GET /api/menu_items` - returns all menu items
* `GET /api/menu_items/:id` - returns an specific menu item
### `order_items`
* `GET /api/order_items` - returns all ordered items
* `GET /api/order_items/:id` - returns an specific ordered item
* `POST /api/order_items` - adds an item to the cart (order items)
* `PATCH /api/order_items/:id` - updates an ordered item (i.e. quantity)
* `DELETE /api/order_items/:id` - removes an item from the order
### `orders` //"ALL ORDERS"
* `GET /api/orders` - returns all previous orders
* `GET /api/orders/:id` - returns a specific order 
* `POST /api/orders` - creates an order with many order items 
### `tickets` //"Current Orders"
* `GET /api/tickets` - returns all current tickets (orders)
* `GET /api/tickets/:id` - returns one specific current order
* `POST /api/tickets` - adds a new ticket to the orders
* `DELETE /api/tickets/:id` - removes an order once it's delivered to customer