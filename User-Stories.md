# User Stories


### Sign up
- As an unregistered user, I want to be able to sign up for a website via the sign up link
	- When I'm on that sign up page, I would like to add my username, email, and password
		* I would like the website to log me in upon a successful completion. 
            * When I enter invalid information in the signup form, I would like the website to inform me of the validations I failed to pass 
            

### Login

 - As a registered user, I would like to be able to login via the login form.
	 - When I'm on the login page
        * I would like to enter my email address and password
            * I would like the website to log me in
- As a registered user using invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries except my password

### Demo User (admin)
 * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in
    * When I'm on the /login page
        - I can click on a Demo User button to log me in and allow me access to give me access to all CRUD functions
           * So that I can test the site's features and functionality without needing to stop and enter credentials

### Log Out
     
 * As a logged in user, I want to log out via an easy to find log out button on the navigation bar
	 * While on any page of the site
		 * I can log out of my account and be redirected to the splash page for unauthenticated users
			 * So that I can easily log out to keep my information secure

# Broke and Hangry

### User Home Page

 - As a logged in user, I would like to have a navigation bar
     * So that I can navigate to a page with a form to add a new recipe to share
- If I use invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries
    * Invalid data would include empty entries or Names or Descriptions that exceed 255 characters each

- As a logged in user, I would like to have a search bar
    * So that I can search for recipes and read their reviews and ratings

- As a logged in user, I want to see a list of recipes on the home page
    * So that I can view potential recipes without that I might not have sought out independently 

### Recipes (full CRUD)

- As a logged in user, I would like to be able to create a new Recipe of my own 
     * So that I can add a name, a description, and instructions to the recipe
     * So that I can add my recipe to a preset category
     * So that I can optionally add ingredients to the recipe
- When I successfully create my recipe
     * I want the recipe page to have a placeholder image for my entry until I upload one for my recipe

- As a logged in user, I would like be directed to the Recipe that I have added
    * So that I can read and edit my Recipe, as well as read reviews and ratings left by other users
    * So that I can add a single photo to my Recipe
    * So that I can create, read, update, and delete ingredients as I please

- As a logged in user, I want to be able to delete any of my recipes

### Ratings and Reviews (full CRUD)

- As a logged in user, I want to be able to access a list of reviews/ratings on a Recipe page
    * So that I can see what other people think about a given Recipe
    * When I make an error in leaving a review, I want the application to notify me of my errors so that I can make corrections prior to submitting my reviews

- As a logged in user, I would like be able to leave my own reviews/ratings for a particular Recipe
    * So that I can share my thoughts about a particular Recipe with other users

- As a logged in user, I would like be able to edit the reviews/ratings I've left
    * So I that can fix typos I may have accidentally left in a review/rating
    * And so that I can alter a review/rating in the event that my thoughts toward a Recipe change

- As a logged in user, I would like be able to delete the reviews/ratings I've left
    * So that I can remove my thoughts on a particular Recipe from public view

### Ingredients (full CRUD)

- As a logged in user, I want to be able to add Ingredients to my Recipes
    * I want to be able to optionally add Ingredients when creating a recipe with the freedom to enter whatever data I choose
    * I want to be able to add additional Ingredients to my Recipes from my individual Recipe pages
    * I want to be able to update or delete my ingredients in the event that I change my recipes
    * If I attempt to submit an empty entry, I want the application to notify me of my error so that I may correct it

### Photos (Partial CRUD)
- As a logged in user, I would like to add a photo to my Recipes
    * So that others can see what my Recipes look like

### Search and Filters (Partial CRUD)
- As a logged in user, I would like to search a Recipe by name via the search bar
    * So that I can find a Recipe that I might like
    * If I search for a recipe that does not exist, I want the application to tell me that my search query returns no results

- As a logged in user, I would like to filter the Recipes by category
    * So that I can see a list of Recipes that match the type of food that I am interested in
    * If no recipes exists in a category that I am searching in, I want the application to let me know that none exists and suggests that I add to said category

### Responsive Design
- As a user, I would like to use this application on any mobile device and its design shifts to accomdate for such viewing