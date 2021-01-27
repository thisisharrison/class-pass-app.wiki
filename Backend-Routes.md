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
// Note: Probably do not need these as I reference schedule and reviews in class document
+ `GET /api/classes/:id/reviews` 
+ `GET /api/classes/:id/schedules` 

### `schedules`
+ `POST /api/schedules` - creates a schedule
+ `PATCH /api/schedules/:id` - edit a schedule
+ `DELETE /api/schedules/:id` - remove a schedule

### `reviews`
+ `POST /api/reviews` - creates a review

### `saves`
+ `POST /api/saves` - saves a class
+ `DELETE /api/saves/:id` - removing from save 

### `bookings`
+ `POST /api/bookings` - book a class
+ `DELETE /api/bookings/:id` - removing booking (should delete from class and user too)