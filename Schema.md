## `users`

| **column name**        |**data type**| **details**                       |
|----------------------|-----------|---------------------------------|
| `id`                   | integer   | not null, primary key           |
| `username`             | string    | not null, indexed, unique       |
| `pass_hash`            | string    | not null                        |
| `session_key`          | string    | not null, indexed, unique       |
 * index on `username, unique: true`
 * index on `session_key, unique: true`
## `stocks`

| **column name**        | **data type** | **details**                       |
|----------------------|-------------|---------------------------------|
| `id`                 | integer     | not null, primary key           |
| `name`               | string      | not null, indexed               |
| `symbol`             | string      | not null, indexed               |

 * index on `name, unique: true`
 * index on `symbol, unique: true`

## `stock_ownerships`
| **column name** | **data type** | **details**                       |
|---------------|-------------|---------------------------------|
| `id`            | integer     | not null, primary key           |
| `user_id`       | integer     | not null, indexed, foreign key  |
| `stock_id`      | integer     | not null, indexed, foreign key  |
| `num_shares`    | integer     | not null                        |

 * `user_id` references `user`
 * `stock_id` references `stock`
 * index on `[:user_id, :stock_id], unique: true`

## `watchlists`
| **column name**        | **data type** | **details**                       |
|----------------------|-------------|---------------------------------|
| `id`                   | integer     | not null, primary key           |
| `user_id`              | integer     | not null, foreign_key           |
 * `user_id` references `users`

## `watchlist_items`
| **column name** | **data type** | **details**                       |
|---------------|-------------|---------------------------------|
| `id`            | integer     | not null, primary key           |
| `watchlist_id` | integer     | not null, indexed, foreign key  |
| `stock_id`      | integer     | not null, indexed, foreign key  |
| `num_shares`    | integer     | not null                        |
 * `watchlist_id` references `watchlists`
 * `stock_id` references `stocks`
 * index on `[:watchlist_id, :stock_id], unique: true`


## `articles`
| **column name** | **data type** | **details**                      |
|---------------|-------------|---------------------------------|
|`id`            | integer     | not null, primary key           |
| `title`         | string      | not null, indexed               |
| `body`          | string      | not null                        |
 * index on `title, unique: true`
