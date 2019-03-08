## `users`

| **column name**        |**data type**| **details**                       |
|----------------------|-----------|---------------------------------|
| `id`                   | integer   | not null, primary key           |
| `username`             | string    | not null, indexed, unique       |
| `pass_hash`            | string    | not null                        |
| `session_key`          | string    | not null, indexed, unique       |
| `buying_power`       | float       | default: 3000                   |

 * index on `username, unique: true`
 * index on `session_key, unique: true`
## `stocks`

| **column name**        | **data type** | **details**                       |
|----------------------|-------------|---------------------------------|
| `id`                 | integer     | not null, primary key           |
| `name`               | string      | not null, indexed               |
| `symbol`             | string      | not null, indexed               |
| `description`        | string      |                                 |
| `ceo`                | string      |                                 |
| `employees`          | integer     |                                 |
| `headquarters`       | string      |                                 |
| `founded`            | integer     |                                 |
| `dividend_yield`     | float       |                                 |

 * index on `name`
 * index on `symbol, unique: true`

## `transactions`
| **column name** | **data type** | **details**                       |
|---------------|-------------|---------------------------------|
| `id`            | integer     | not null, primary key           |
| `user_id`       | integer     | not null, indexed, foreign key  |
| `symbol`        | string      | not null, indexed, foreign key  |
| `transaction_type`| string | not null                           |
| `stock_price`   | float       | not null                        |
| `num_shares`    | integer     | not null                        |

 * `user_id` references `user`
 * `symbol` references `stock`
 * index on `user_id`
 * index on `symbol`

## `stock_watches`
| **column name** | **data type** | **details**                  |
|---------------|-------------|---------------------------------|
| `id`            | integer     | not null, primary key           |
| `user_id`       | integer     | not null, indexed, foreign key  |
| `symbol`      | string     | not null, indexed, foreign key  |

 * `user_id` references `users`
 * `symbol` references `stocks`
 * index on `[:user_id, :symbol], unique: true`
 * index on `symbol`