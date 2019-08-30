# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints

###  `users`
* `POST /api/users` -Sign Up

###  `session`
* `POST /api/session` -Log In
* `DELETE /api/session` -Log Out

### `spots`
* `GET /api/spots` -return all spots ( filtered by searching conditions )
* `GET /api/spots/:spotId` -return a spot

### `reviews`
* `GET /api/spots/:spotId/reviews` - return relevant reviews ( filtered by spotId )
* `POST /api/spots/:spotId/reviews` - create a review
* `PATCH /api/spots/:spotId/reviews/:reviewId` - edit a review
* `DELETE /api/spots/:spotId/reviews/:reviewId` - remove a review

### `bookings`
* `GET /api/bookings/` - return relevant bookings ( filtered by current_userId )
* `POST /api/bookings/` - make a reservation
* `DELETE /api/bookings/:bookingId` -remove a reservation





