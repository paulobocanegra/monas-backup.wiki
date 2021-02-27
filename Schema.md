## **`users`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
|  `id    `      |       integer      |  not null, primary key   |
| `email`| string | not null, indexed, unique |
| `password_digest `| string | not nul |
| `session_token` | string | not null, indexed, unique  |
| `address_id` | string  | not null |
| `phone number` | string | not null | 
| `created_at `| datetime | not null |
| `updated_at` | datetime | not null |
* Index on `id, unique: true`
* Index on `email, unique: true`
* index on `session_token, unique: true`

## **`addresses`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
|  `id    `      |       integer      |  not null, primary key   |
| `street` | string | not null |
| `city` | string | not null |
| `state` | string | not null |  
| `apt_num` | string | 
| `zip_code` | string | not null |
| `created_at `| datetime | not null |
| `updated_at` | datetime | not null |
* Index on `id, unique: true`
* Belongs to User

## **`menu-items`**
| Column name  |     Data Type      |  Details                 |
|--------------|:------------------:|-------------------------:|
| `id` | integer |  not null, primary key, indexed  |
| `name` | string | not null |
| `description` | text | not null |
| `price` | integer | not null |
| `ingredients` | string |
| `size` | string |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `id, unique: true`


## **`order-items`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`          |       integer      |  not null, primary key   |
| `user_id` | integer | not null, indexed, foreign key |
| `menu_item_id` | integer | not null, indexed, foreign key |
| `quantity` | integer | not null |
| `remove-items` | string | 
| `notes` | string | 
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `user_id, unique: true`
* index on `menu-item-id`
* Joint table

## **`current-orders`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`          |       integer      |  not null, primary key   |
| `orders` | string |
| `complete` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `id`
* Joint table

## **`tickets`**
| Column name  |     Data Type      |  Details  |
|----------|:-------------:|------:|
|  `id`          |       integer      |  not null, primary key   |
| `order_id` | string |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `user_id, unique: true`
* index on `menu-item-id`
* Joint table


