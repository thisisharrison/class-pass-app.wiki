# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | required, primary key     |
| `fname`           | string    |                           |
| `lname`           | string    |                           |
| `email`           | string    | required                  |
| `password`        | string    | required                  |
| `bio`             | string    |                           |
| `isAdmin`         | boolean   | required                  |
| `createdAt`       | datetime  | required                  |
| `updatedAt`       | datetime  | required                  |


## `classes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | required, primary key          |
| `name`               | string    | required                       |
| `bio`                | string    | required                       |
| `admin`              | integer   | UserSchema, foreign key        |
| `users`              | array     | UserSchema                     |
| `tags`               | array     | TagSchema                      |
| `languages`          | array     | LanguageSchema                 |
| `averageRating`      | integer   |                                |
| `reviews`            | array     | ReviewSchema                   |
| `startTime`          | datetime  | required                       |
| `endTime`            | datetime  | required                       |
| `createdAt`          | datetime  | required                       |
| `updatedAt`          | datetime  | required                       |

  
## `bookings`
| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `user`            | integer   | required, UserSchema, indexed, foreign key   |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `createdAt`       | datetime  | required                                     |
| `updatedAt`       | datetime  | required                                     |


## `saves`
| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `user`            | integer   | required, UserSchema, indexed, foreign key   |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `createdAt`       | datetime  | required                                     |
| `updatedAt`       | datetime  | required                                     |

// TBD: Should Bookings and Saves use array of class
// TBD: Should Bookings and Saves include in UserScehma

## `tags`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | required, primary key          |
| `name`            | string    | required                       |
| `createdAt`       | datetime  | required                       |
| `updatedAt`       | datetime  | required                       |


## `taggings`
| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `tag`             | integer   | required, TagSchema, indexed, foreign key    |
| `createdAt`       | datetime  | required                                     |
| `updatedAt`       | datetime  | required                                     |

// TBD: Do we need Taggings if ClassSchema includes tagSchema array

## `languages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | required, primary key          |
| `name`            | string    | required                       |
| `createdAt`       | datetime  | required                       |
| `updatedAt`       | datetime  | required                       |


## `reviews`
| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `user`            | integer   | required, UserSchema, indexed, foreign key   |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `rating`          | integer   | required                                     |
| `text`            | string    | required                                     |
| `createdAt`       | datetime  | required                                     |
| `updatedAt`       | datetime  | required                                     |
