# Backend Routes

## HTML

+ `GET /` - returns landing page

## API Endpoints

### `users`
+ `GET /api/register` - create an account
+ `POST /api/login` - redirects to classes

### `classes`
+ `GET /api/classes` - returns relevant classes (filtered by `req.data`)
+ `GET /api/classes/:id` - returns single class
+ `POST /api/classes` - creates a class
+ `PATCH /api/classes/:id` - edit a class
+ `DELETE /api/classes/:id` - remove a class
+ `GET /api/classes/:id/classtimes` - return all class time of a class

### `classtimes`
+ `POST /api/classtimes` - creates a class time
+ `PATCH /api/classtimes/:id` - edit a class time
+ `DELETE /api/classtimes/:id` - remove a class time

### `saves`
+ `POST /api/saves` - saves a class
+ `DELETE /api/saves/:id` - removing from save 

### `bookings`
+ `POST /api/bookings` - book a class
+ `DELETE /api/bookings/:id` - removing booking (should delete from class and user too)

# Bonus

### `classes`
+ `GET /api/classes/:id/reviews` 

### `reviews`
+ `POST /api/reviews` - creates a review