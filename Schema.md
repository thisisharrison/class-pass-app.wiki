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
    // embedding classes with ids as keys
    saves: {  
        'CCC': {_id: 'CCC', name: ...}, 
    }, 
    // embedding schedule with ids as keys,
    // and only the class ref, startTime and endTime
    // bookings should get deleted by user or if startTime < currentTime
    bookings: {
        'SSS': {_id: 'SSS', class: ObjectId("CCC"), startTime: ..., endTime: ...}
    }
}
```

## `classes`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | required, primary key          |
| `name`               | string    | required                       |
| `bio`                | string    | required                       |
| `admin`              | integer   | UserSchema, foreign key        |
| `tags`               | array     | string embedded                |
| `languages`          | array     | required, string embedded      |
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
    tags: [ 'Meditation' ],
    languages: [ 'English', 'Spanish' ],
    numReviews: 21,
    averageRating: 4.8,
    reviews: [ // array of references to review documents
        ObjectID("RRR")
    ],
    schedules: [ // array of schedule documents
        ObjectID("SSS")
    ]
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
    bookings: [ 
        // array of references to booking documents
        ObjectID("BBB")
    ],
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


