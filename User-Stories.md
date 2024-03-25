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

When I'm on the /fauxtweets page:
I can view the ten most recently posted FauxTweets.
So that I can read and interact with the thoughts and memes of my friends.
As a logged in or logged out user, I want to be able to view a specific FauxTweet and its associated FauxComments and FauxLikes.

* View tasks
 * As a logged in user, I want to view all tasks for the day.

Create FauxTweets
As a logged in user, I want to be able to post new FauxTweets.
When I'm on the /new-fauxtweet page:
I can write and submit a new FauxTweet.
So that I can share my thoughts and memes with my friends.
Viewing FauxTweets
As a logged in or logged out user, I want to be able to view a selection of the most recent FauxTweets.



When I'm on the /fauxtweets/:id page:
I can view the content of the FauxTweet, as well as the associated FauxComments and FauxLikes.
So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the FauxComments.
Updating FauxTweets
As a logged in user, I want to be able to edit my FauxTweets by clicking an Edit button associated with the FauxTweet anywhere that FauxTweet appears.
When I'm on the /fauxtweets, /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Edit" to make permanent changes to FauxTweets I have posted.
So that I can fix any errors I make in my FauxTweets.
Deleting FauxTweets
As a logged in user, I want to be able to delete my FauxTweets by clicking a Delete button associated with the FauxTweet anywhere that FauxTweet appears.
When I'm on the /fauxtweets, /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Delete" to permanently delete a FauxTweet I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.



## 2. Market (an alternative to a shop)

Create Comments
As a logged in user, I want to be able to post new comments.
When I'm on the /fauxtweets page:
I should be able to click on the "create comment" button.
I can write and submit a new comment on a FauxTweet.
So that I can share my comments with my friends about that FauxTweet.
Viewing Comments
As a logged in or logged out user, I want to be able to view a selection of the most recent comments on a FauxTweet.
When I'm on the /fauxtweets page:
I can view the ten most recently posted comments.
So that I can read and interact with the thoughts and memes of my friends.
Updating Comments
As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the FauxTweet.
When I'm on the /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Edit" to make permanent changes to comments that I have posted.
So that I can fix any errors I make in my comments.
Deleting Comments
As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the FauxTweet.
When I'm on the /fauxtweets/:id, or /users/:id/fauxtweets pages:
I can click "Delete" to permanently delete a Comment I have posted.
So that when I realize I shouldn't have publicly said something, I can easily remove it.