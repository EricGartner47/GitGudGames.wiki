![Database Schema](https://github.com/EricGartner47/GitGudGames/blob/main/planning/database_schema.png)

[Database link](https://dbdiagram.io/d/61e82649bb7a646986ff0d89)

## Users
| Column name    | Data Type     | Details                   |
| -------------- | ------------- | ------------------------- |
| id             | integer       | not null, PK              |
| username       | string        | not null, unique          |
| email          | string        | not null, indexed, unique |
| hashed_password| string.binary | not null                  |
| created_at     | timestamp     | not null                  |
| updated_at     | timestamp     | not null                  |

## Shelves
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| title         | string        | not null                  |
| user_id       | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `user_id` references `users` table

## Games
| Column name   | Data Type     | Details                   |
| ------------- | ------------- | ------------------------- |
| id            | integer       | not null, PK              |
| title         | string        | not null                  |
| rating        | integer       |                           |
| genre         | string        |                           |
| notes         | string        |                           |
| completed     | Boolean       | not null, default false   |
| shelf_id      | integer       | not null, FK              |
| user_id       | integer       | not null, FK              |
| created_at    | timestamp     | not null                  |
| updated_at    | timestamp     | not null                  |
* `user_id` references `users` table
* `shelf_id` references `shelves` table