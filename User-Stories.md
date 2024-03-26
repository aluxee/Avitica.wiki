Welcome to the Avitica wiki where you'll find User Stories below!

# Users

## Sign Up

* As an unregistered and unauthorized user of Avitica, I want to be able to sign up using a sign up form modal.
* On the `/signup` page/modal:
  * I would like to be able to enter my username (limited character use of letters a-z, numbers 0-9 with a max limit of 20 and min limit of 6), an email, and a preferred password (including confirmed password) on a clearly laid out form.
  * I would like to be able to log in upon successful submission of the signup form and led directly to the site's main functionality as a logged in user of Avitica.
* Upon entering invalid data on the sign up form:
  * I would like a clear indication or prompt from the website informing me where the validation(s) have failed.
   * This includes maintaining the form with inputted entries (except the password)
  * To be able to reattempt filling out the sign up form without the loss of valid data
* After successful sign up prompted by sign up form modal, I want to be prompted to the second phase of sign up where I can create my own avatar:
  * Includes a welcome page to welcome new user, who we are, explain next steps without a next button below the prompt.
    * To guide the user on next steps of sign up
  * Split into 4 required categories for customization: 
    * Body: A choice between two sample body forms
    * Skin Tone: A choice among eight sample skin tones
    * Hair: Split into 4 subcategories--
      * Color:
      * Bangs:
      * Style:
      * Facial:
    * Extras: A choice between two sample body forms

    

## Log In

* As a registered and unauthorized user of Avitica, I want to be able to log in using a log in form modal.
 * On the `/login` page/modal:
   * I would like to be able to enter my username (with a reminder of case-sensitivity) and password on a clearly laid out form.
   * I would like the website to successfully log me in after correctly submitting log in data.
     * Leads directly to the site's main functionality as a logged in user of Avitica.
  * Upon entering invalid data on the log in form:
    * I would like a clear indication or prompt from the website informing me where the validation(s) have failed.
      * This includes maintaining the form with inputted entries (except the password)
    * To be able to reattempt log in within the log in form without the loss of username data

## Demo User

* As an unregistered and unauthorized user of Avitica, I want an easily detectable button on both the `/signup` and `/login` page/modals allowing visitation of this website as a guest without having to sign up or log in.
 * When I'm on either `/signup` or `/login` page/modals:
   * Click on the demo user button to log me in successfully allowing me access like a regular user
     * To be able to test the functionality of the site without stopping to insert credentials

## Log Out

* As a registered logged in user of Avitica, I want to log out via click of the User icon drop down menu displaying a log out option located on the nav bar.
 *  On any page of the site:
   * Log out of my account and be redirected to the home page of Avitica in the perspective of an unregistered and unauthorized user.
     * Easy log out to keep my user information secure.

_________
## 1. Tasks (an alternative to to-do's/habits/dailies)


* View Tasks
* On the "/tasks" page (home page with tasks):
 * As a logged in user, I want to view all tasks for the day, up to ten tasks that have been posted by user (self)
   * To read and be able to interact with the tasks for completion


* Create Tasks
* As a logged in user, I want to be able to post new tasks, with a limitation of ten tasks posted
* On the "/tasks/new" page:
  * To write and submit a new task and complete enough of them to earn gold for shopping at the market


* Edit Tasks
* On the "/tasks", "/tasks/:id" page:
  * I can view the content of the task and be able to edit it's contents inside the modal and post changes
  * So that I can fix any errors I make in my tasks.

* Deleting Tasks
* On the "/tasks", "/tasks/:id" page:
  * As a logged in user, I want to be able to delete my tasks by clicking a Delete button when the task is open for edit at the very bottom of its modal.
  * Able to click "Delete this Task" to permanently delete a task I have posted/created.
    * So that if I've made a mistake or changed my mind of having such task listed, I can permanently delete the task


## 2. Market (an alternative to a shop)

* View Market
* On the "/market" page: 
  * As a logged in user, I want to be able to view all purchasable items and gear in the market
    * Items are good to boost certain characteristics of avatar in battle
    * To use gear that will increase chance of winning in a battle

* Post Market Items/Gear
* On the "/market/market-items" page:
  * As a logged in user, I want to be able to add items to my cart.
  * To be able to click on the desired item/gear and add it to my cart.
  * For purchase to utilize such item/gear in battle.

* Updating Market Items/Gear
  * On the "/market/market-items/:id": 
   * As a logged in user, I want to be able to edit my market cart by clicking the Edit button associated with the list of items/gear added to such cart.
I can click "Edit" to make permanent changes to my list of market items that I have posted.
So that I can fix any errors I make in my cart.

* Deleting Market Items
  * On the "/market/market-items/:id"
    * As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the market items.
    * I can click "Delete" to permanently delete an item/gear I have added.
      * For the realization of that item or gear being too expensive or not necessary for my battle plan, I can then easily remove it/them.