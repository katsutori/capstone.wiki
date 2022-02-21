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
  * `GET /recipes/:id/photos/upload`
  * `GET /search/query`
  * `GET /categories/:id/`


### `/recipes/:id`

Allow users to view a specific recipe that displays images, reviews, ingredients, and other relevant recipe information


