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
| `photo`           | string    | required                  |
| `saves`           | array     | classSchema               |
| `bookings`        | array     | scheduleSchema            |
| `createdAt`       | datetime  | required                  |
| `updatedAt`       | datetime  | required                  |

```js
{
    fname: 'Peter',
    lname: 'Griffin',
    email: 'pgriffin@gmail.com',
    password: 'stewie123', (hashed)
    bio: 'Trying to loose weight',
    isAdmin: false,
    photo: 'http://imgurl.com',
    // allows cascade delete for when class or schedule is cancelled
    saves: [classSchema],
    bookings: [scheduleSchema]
}
```

## `classes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | required, primary key          |
| `name`               | string    | required                       |
| `bio`                | string    | required                       |
| `admin`              | integer   | UserSchema, indexed, foreign key        |
| `tags`               | array     | string, indexed                |
| `languages`          | array     | required, indexed, embedded      |
| `newReviews`         | integer   |                                |
| `averageRating`      | integer   |                                |
| `reviews`            | array     | ReviewSchema                   |
| `schedules`          | array     | ScheduleSchema                 |
| `createdAt`          | datetime  | required                       |
| `updatedAt`          | datetime  | required                       |

Class -|-< Review
Class -|-< Schedule

```js
{
    name: 'Breathing and Meditation',
    bio: 'Welcome...',
    admin: 'Zen master',
    tags: [ 'Meditation' ], // Plan how to query it 
    languages: [ 'English', 'Spanish' ], // Plan how to query it 
    numReviews: 21,
    averageRating: 4.8,
    reviews: [ReviewSchema], 
    schedules: [ScheduleSchema] 
}
```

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

```js
{
    user: ObjectID("123"),
    class: ObjectID("CCC"),
    rating: 5, 
    text: 'amazing!'
}
// Embedding also works if user can only make one review
{
    class: ObjectID("CCC),
    reviews: [{
        user: 
        rating: 
        text:
    }]
}
```

## `schedules`
| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `bookings`        | array     | required, BookingSchema                      |
| `createdAt`       | datetime  | required                                     |
| `updatedAt`       | datetime  | required                                     |

Schedule -|-< Booking
```js
{
    class: ObjectID("CCC"),
    bookings: [BookingSchema],
    startTime: ..., // UTC date time
    endTime: ... // UTC date time
}
```

## `bookings`
| column name       | data type | details                                           |
|:------------------|:---------:|:--------------------------------------------------|
| `id`              | integer   | required, primary key                             |
| `user`            | integer   | required, UserSchema, indexed, foreign key        |
| `schedule`        | integer   | required, ScheduleSchema, indexed, foreign key    |
| `createdAt`       | datetime  | required                                          |
| `updatedAt`       | datetime  | required                                          |

```js
{
    user: ObjectId("123"),
    shcedule: ObjectID("SSS")
}
```


// Note: We probably do not need these following

## `saves`
| column name       | data type | details                                      |
|:------------------|:---------:|:---------------------------------------------|
| `id`              | integer   | required, primary key                        |
| `user`            | integer   | required, UserSchema, indexed, foreign key   |
| `class`           | integer   | required, ClassSchema, indexed, foreign key  |
| `createdAt`       | datetime  | required                                     |
| `updatedAt`       | datetime  | required                                     |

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

## `languages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | required, primary key          |
| `name`            | string    | required                       |
| `createdAt`       | datetime  | required                       |
| `updatedAt`       | datetime  | required                       |


