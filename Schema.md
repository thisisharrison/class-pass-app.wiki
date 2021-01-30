# Database Schema

## `User`
User -|-< Class saved  
User -|-< ClassTime booked

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | required, primary key     |
| `fname`           | string    |                           |
| `lname`           | string    |                           |
| `email`           | string    | required                  |
| `password`        | string    | required                  |
| `bio`             | string    |                           |
| `isAdmin`         | boolean   | required                  |
| `photo`           | string    | required                  |
| `saves`           | array     | ClassSchema               |
| `bookings`        | array     | ClassTimeSchema            |

```js
{
    fname: 'Peter',
    lname: 'Griffin',
    email: 'pgriffin@gmail.com',
    password: 'stewie123', (hashed)
    bio: 'Trying to loose weight',
    isAdmin: false,
    photo: 'http://imgurl.com',
    saves: [ClassSchema],
    bookings: [ClassTimeSchema]
}
```

## `Class`
Class -|-< Taggings

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | required, primary key          |
| `name`               | string    | required                       |
| `bio`                | string    | required                       |
| `admin`              | integer   | UserSchema, indexed, foreign key        |
| `tags`               | array     | TaggingSchema, indexed                |
| `languages`          | array     | required, indexed, embedded      |

```js
{
    name: 'Breathing and Meditation',
    bio: 'Breathe You Shall',
    admin: 'Yoda',
    tags: [ TaggingSchema ], 
    languages: [ 'English', 'Spanish' ]
}
```

## `ClassTime`
User -|-< ClassTime >-|- Class

| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `students`        | array     | required, UserSchema                      |
| `startTime`       | datetime  | required                                     |
| `endTime`       | datetime  | required                                     |

```js
{
    class: ObjectID("CCC"),
    students: [UserSchema], 
    startTime: ..., // UTC date time
    endTime: ... // UTC date time
}
```

## `Tag`

| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | required, primary key          |
| `name`            | string    | required                       |
| `createdAt`       | datetime  | required                       |
| `updatedAt`       | datetime  | required                       |


## `Tagging`
Class -|-< Taggings

| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `tag`             | integer   | required, TagSchema, indexed, foreign key    |
| `createdAt`       | datetime  | required                                     |
| `updatedAt`       | datetime  | required                                     |


# Bonus

## `Review`
| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `user`            | integer   | required, UserSchema, indexed, foreign key   |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `rating`          | integer   | required                                     |
| `text`            | string    | required                                     |


```js
{
    user: ObjectID("123"),
    class: ObjectID("CCC"),
    rating: 5, 
    text: 'amazing!'
}
```