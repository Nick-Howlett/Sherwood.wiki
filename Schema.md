## `users`

| *column name*        |*data type*| *details*                       |
|----------------------|-----------|---------------------------------|
| `id`                   | integer   | not null, primary key           |
| `username`             | string    | not null, indexed, unique       |
| `pass_hash`            | string    | not null                        |
| `session_key`          | string    | not null, indexed, unique       |
 * index on `username, unique: true`
 * index on `session_key, unique: true`
## `stocks`

| *column name*        | *data type* | *details*                       |
|----------------------|-------------|---------------------------------|
| `id`                   | integer     | not null, primary key           |
| `name`                 | string      | not null, indexed               |
| `code`                 | string      | not null, indexed               |
| `ceo`                  | string      | not null                        |
| `employees`            | integer     | not null                        |
| `hq_location`          | string      | not null                        |
| `founded`              | integer     | not null                        |
| `market_cap`           | integer     | not null                        |
| `price_earnings_ratio` | float       | not null                        |
| `avg_vol`              | float       | not null                        |
 * index on `name, unique: true`
 * index on `code, unique: true`

## `watchlists`
| *column name*        | *data type* | *details*                       |
|----------------------|-------------|---------------------------------|
| `id`                   | integer     | not null, primary key           |
| `user_id`              | integer     | not null, foreign_key           |
 * `user_id` references `users`

## `watchlist_items`
| *column name* | *data type* | *details*                       |
|---------------|-------------|---------------------------------|
| `id`            | integer     | not null, primary key           |
| `watchlist_id` | integer     | not null, indexed, foreign key  |
| `stock_id`      | integer     | not null, indexed, foreign key  |
| `num_shares`    | integer     | not null                        |
 * `watchlist_id` references `watchlists`
 * `stock_id` references `stocks`
 * index on `watchlist_id`
 * index on `stock_id`

## `articles`
| *column name* | *data type* | *details*                       |
|---------------|-------------|---------------------------------|
|id            | integer     | not null, primary key           |
| title         | string      | not null, indexed               |
| body          | string      | not null                        |
 * index on `title, unique: true`
