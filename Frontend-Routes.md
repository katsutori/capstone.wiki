# User-facing routes

## Logged Out Views

If user is NOT logged in, the user login and sign up buttons will display on a splash page. The add-a-recipe and search functions will redirect to the login form. 

### `/`

  * `GET /`
  * `GET /login`
  * `GET /signup`

## Logged In Views

If the user IS logged in, they will be redirected to a "/" view exclusively for logged in users. The logged in "/" view will allow users to search for recipes by search query or category and see suggested recipes.

### `/`

  * `GET /recipes/:id`
  * `GET /recipes/new`
  * `GET /recipes/:id/edit`
  * `GET /recipes/:id/photos/upload`
  * `GET /search/query`
  * `GET /categories/:id/`


### `/recipes/:id`

Allows logged-in users to view a specific recipe that displays images, reviews, ingredients, and other relevant recipe information. This page view also allows users to CRUD ingredients, reviews, and photos (CR) under their ownership.

### `/recipes/new`
Allows logged-in users to add new recipes, place those recipes into categories, and optionally add ingredients to those recipes.

### `/recipes/:id/edit`
Allows logged-in users to edit recipes under their ownership.

### `/recipes/:id/photos/upload`
Allows logged-in users to add a photo to a recipe under their ownership.

### `/search/query`
Allows logged-in users to search for recipes by name.

### `/categories/:id`
Allows logged-in users to view recipes by categories.