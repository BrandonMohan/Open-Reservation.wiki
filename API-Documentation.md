API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Restaurants
A logged in user can Create, Update, and Delete a restaurant.
* <code>POST /restaurants</code>
* <code>PUT /restaurants/:id</code>
* <code>DELETE /restaurants/:id</code>

## Reviews
A logged in user can Create, Update, and Delete a review
* <code>POST /restaurants/:id/reviews</code>
* <code>PUT /restaurants/:id/reviews/:id</code>
* <code>DELETE /restaurants/:id/reviews/:id</code>

## AWS
A logged in user can add a image as a logo to a restaurant when creating.
* <code>POST /restaurants</code>

## Search 
A logged in user can search for a specific restaurant and select it to be directed to its individual page.
* <code> PUT /restaurants/search/all</code>

