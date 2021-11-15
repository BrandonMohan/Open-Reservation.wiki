API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Restaurants
A logged in user can Create, Update, and Delete a restaurant.
* <code>POST /restaurants</code>
* <code>PUT /restaurants/:id</code>
* <code>DELETE /restaurants/:id</code>

## Reservations
A logged in user can Create, Update, and Delete a reservation.
* <code>POST /restaurants/:id/reservations</code>
* <code>PUT /restaurants/:id/reservations/:id</code>
* <code>DELETE /restaurants/:id/reservations/:id</code>

## Reviews
A logged in user can Create, Update, and Delete a review
* <code>POST /restaurants/:id/reviews</code>
* <code>PUT /restaurants/:id/reviews/:id</code>
* <code>DELETE /restaurants/:id/reviews/:id</code>

## User Profile
A logged in user can Create, Update, and Delete a profile page.
* <code>POST /users</code>
* <code>PUT /users/:id</code>
* <code>DELETE /users/:id</code>