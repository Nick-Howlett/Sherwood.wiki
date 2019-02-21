
##`users`
```
| column name          | data type | details                         |
|----------------------|-----------|---------------------------------|
| id                   | integer   | not null, primary key           |
| username             | string    | not null, indexed, unique       |
| pass_hash            | string    | not null                        |
| session_key          | string    | not null, indexed, unique       |
|                      |           |                                 |
```