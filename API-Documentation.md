# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Recipes
* A logged in member user may CRUD recipes.
  * `GET /api/recipes`
  * `POST /api/recipes/new`
  * `PATCH /api/recipes/edit/<int:id>`
  * `DELETE /api/recipes/delete/<int:id>`

## Reviews
* A logged in member user CRUD reviews.

  * `GET /api/reviews`
  * `POST /api/reviews`
  * `PATCH /api/reviews/<int:id>`
  * `DELETE /api/reviews/<int:id>`

## Ingredients
* A logged in member user may CRUD ingredients.

  * `GET /api/ingredients`
  * `POST /api/ingredients`
  * `PATCH /api/ingredients/<int:id>`
  * `DELETE /api/ingredients/<int:id>`

## Photos
* A logged in member user may get and add photos.
  * `GET /api/photos`
  * `POST /api/photos/new`


 