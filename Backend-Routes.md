# Backend Routes

## HTML

+ `GET /` - returns e-commerce homepage*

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

### `reviews`
+ `POST /api/reviews` - creates a review

### `saves`
+ `POST /api/saves` - saves a class
+ `DELETE /api/saves/:id` - removing from save 

### `bookings`
+ `POST /api/bookings` - book a class
+ `DELETE /api/bookings/:id` - removing booking

Note: e-commerce homepage is for display, not part of class app.