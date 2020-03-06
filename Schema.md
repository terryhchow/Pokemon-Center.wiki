## `Users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, unique          |
| email           | string    | not null, unique, indexed |
| name            | string    | not null                  |
| address         | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Products`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, unique          |
| name        | string    | not null, unique, indexed |
| description | string    | not null                  |
| size        | string    |                           |
| category    | string    | not null                  |
| price       | string    | not null                  |
* index on `name, unique: true`

## `Cart Items`
| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, unique  |
| user_id     | integer   | not null, indexed |
| product_id  | integer   | not null, indexed |
| quantity    | integer   | not null          |
* index on `user_id`
* index on `product_id`
