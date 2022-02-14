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
		 * I can log out of my account and be redirected to the splash page for unautehtnicated users
			 * So that I can easily log out to keep my information secure

# Broke and Hangry

### User Home Page

 - As a logged in user, I would like to have a navigation bar
     * So that I can navigate to a page with a form to add a new recipe to share
- If I use invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries

- As a logged in user, I would like to have a search bar
    * So that I can search for recipes and read their reviews and ratings

- As a logged in user, I want to see a list of recipes on the home page
    * So that I can view potential recipes without that I might not have sought out independently 

### Recipes (CRUD)

- As a logged in user, I would like to be able to create a new Recipe of my own 
     * So that I can add a name, a description, and ingredients to the recipe

- As a logged in user, I would like be directed to the Recipe that I have added
    * So that I can read and edit my Recipe, as well as read reviews and ratings left by other users

- As a logged in user, I want to be able to delete any of my recipes

### Ratings and Reviews (CRUD)

- As a logged out user, I want to be able to access a list of reviews/ratings on a Recipe page
    * So that I can see what other people think about a given Recipe

- As a logged in user, I would like be able to leave my own reviews/ratings for a particular Recipe
    * So that I can share my thoughts about a particular Recipe with other users

- As a logged in user, I would like be able to edit the reviews/ratings I've left
    * So I can fix typos I may have accidentally left in a review/rating
    * And so that I can alter a review/rating in the event that my thoughts toward a Recipe change

- As a logged in user, I would like be able to delete the reviews/ratings I've left
    * So that I can remove my thoughts on a particular Recipe from public view

### Photos (Partial CRUD)
- As a logged in user, I would like to add photos to my Recipes, as well as others
    * So that others can see what my Recipe looks like, as well as what my rendition of others recipes look like

- As a logged in user, I want to be able to delete my photos
    * In the event that I no longer want my photos shared

### Search and Filters (Partial CRUD)
- As a logged in user, I would like to search a Recipe by name via the search bar
    * So that I can find a Recipe that I might like

- As a logged in user, I would like to filter the Recipes by category
    * So that I can see a list of Recipes that match the type of food that I am interested in