# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `fname`           | string    | not null, indexed, unique |
| `lname`           | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password`        | string    | not null                  |
| `bio`             | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |


## `classes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `bio`                | integer   | not null, indexed, foreign key |
| `user`               | integer   | not null, indexed, foreign key |
| `start_time`         | integer   | not null, indexed, foreign key |
| `end_time`           | integer   | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

  
## `bookings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user`            | integer   | not null, indexed, foreign key |
| `class`           | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


## `saves`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user`            | integer   | not null, indexed, foreign key |
| `class`           | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


## `tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |


## `taggings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `class`           | integer   | not null, indexed, foreign key |
| `tag`             | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |