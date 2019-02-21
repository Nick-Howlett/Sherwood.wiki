## `users`

| *column name*        |*data type*| *details*                       |
|----------------------|-----------|---------------------------------|
| `id`                   | integer   | not null, primary key           |
| `username`             | string    | not null, indexed, unique       |
| `pass_hash`            | string    | not null                        |
| `session_key`          | string    | not null, indexed, unique       |
 * index on `username, unique: true`
 * index on `session_key, unique: true`