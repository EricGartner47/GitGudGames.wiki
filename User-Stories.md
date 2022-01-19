# Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form
  * When I'm on the `/signup` page
    * I would like to be able to enter my email, username, and password on a sign-up form
    * I would like the site to log me in upon successful completion of the sign-up form 
      * So that I can access the site's functionality
  * When I enter invalid data on the sign-up form
    * I would like the site to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password)
      * So that I can try again without needing to refill forms I entered valid data into
## Log In
* As a registered and unauthorized user, I want to be able to log in via a log-in form
  * When I'm on the `/login` page
    * I would like to enter my username and password on a form 
    * After successful completion of the login form, I would like to be redirected to the user interface
      * So that I can access the site's functionality
  * When I enter invalid data
    * I would the site to inform me that I entered invalid data
      * So that I can try again
## Demo User
* As an unregistered and unauthorized user, I would like an easy-to-find button that allows me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/signup` or `/login` page
    * I can click on a Demo User button to log in and allow me access as a normal user
      * So that I can test the site's features without needing to stop and enter credentials
## Log Out
* As a logged-in user, I want to log out via an easy-to-find log out button on the navigation bar
  * While on any page of the site:
    * I can log out of my account and I would like to be redirected to the home page
      * So that I can easily log out to keep my information secure 

***
# Games
## Create Games
* As a logged-in user, I want to be able to create a game 
  * When I'm on the `/game/:id` page 
    * I can write and submit a new game
      * So that I can read game
## View Games
* As a logged-in user, I want to be able to view game
  * When I'm on the `/game/:id` page
    * I can view the game page I selected
      * So that I can read and interact with the game
## Update Games
* As a logged-in user, I want to be able to update a game I created
  * When I am on the `/game/:id/edit` page
    * I can view the content of the game
      * So that I can read and update the game
## Delete Tasks
* As a logged-in user, I want to be able to delete a task I created
  * When I am on the `/game/:id` or `/bookshelf/:id/game/:id/edit` page
    * I can view the content of the game
      * So that I can read and delete the game

***
# Bookshelves 
## Create Bookshelves
* As a logged-in user, I want to be able to create a new list
  * From the navigation bar
    * I can click a button to create a new bookshelf
      * So that I can add a new bookshelf to my list of shelves
## View Bookshelves
* As a logged-in user, I want to be able to view my shelves
    * I can see all of the shelves
      * So that I can select a shelf and see its games
## Update Shelves
* As a logged-in user, I want to be able to update a shelf on my list
    * I can select the option to rename a shelf
      * So that I can update its name and save it
## Delete Shelves 
* As a logged-in user, I want to be able to delete a shelf on my list
    * I can select the option to delete a shelf
      * So that I can remove it from my list of shelves

***
# Progress Summary
## View Progress Summary
* As a logged-in user, I want to be able to see a summary of my game's information
  * When I am on the `/home/:id/` page
    * I can see the my most recent incomplete games, whether I beat the game or still in progress, and number of unfinished games
      * So that I can see a high-level summary of games on my shelves

***
# Search
## Task Search
* As a logged-in user, I want to be able to search for games
  * From the navigation bar
    * I can enter a search by keyword
      * So that I can see all of the games that contain the keyword in the title or the genre 
