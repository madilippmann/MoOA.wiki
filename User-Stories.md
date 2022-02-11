1.# Users

## Sign Up

* As an unregistered user, I want to be able to sign up for the website via a sign-up form.

     * When I'm on the /signup page:
         * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
         * I would like the website to log me in upon successful completion of the sign-up form.

     * When I enter invalid data on the sign-up form:
         * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
             * So that I can try again without needing to refill forms I entered valid data into.


## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-in form.
       * So that I can seamlessly access the site's functionality
   * When I enter invalid data on the log-in form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
          * So that I can try again without needing to refill forms I entered valid data into.

## Demo User / Public
* As an unregistered and unauthorized user, I would like an easy-to-find demo user button on both the /signup and /login pages that allows me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to create credentials.     
* As an unregistered and unauthorized user, I would like to be able to access posts, profiles, and the feed without being able to sign in, but will not have the functionality to add comments or like a post.
   

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the side bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying recent posts.
            * So that I can easily log out to keep my information secure.

## Posts
Create posts
As a logged in user, I want to be able to create new posts.
When I'm on the /new-post page:
I can submit a new post.
So that I can share my artwork to the userbase.
I would like to add a description of my artwork.

Viewing Posts
As a logged in or logged out user, I want to be able to view a selection of the most recent posts.

### When I'm on the /home page:
I can view the 20 most recently posted posts.
So that I can view new artwork as it is uploaded.
As a logged in or logged out user, I want to be able to view a specific post and its associated comments and likes.

### When I'm on the /posts/:id page:
I can view the content of the Post, as well as the associated comments and likes.
So that I can read and interact with the thoughts of other users, and add my own thoughts in the comments.

## Updating Posts
As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post anywhere that post appears.
When I'm on the /posts, /posts/:id, or /users/:id/posts pages:
I can click "Edit" to make permanent changes to the posts I have created.
So that I can fix any errors I make in my posts.

## Deleting Posts
As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post anywhere that post appears.
When I'm on the /posts, /posts/:id, or /users/:id/posts pages:
I can click "Delete" to permanently delete a post I have posted.
So that when I realize I shouldn't have publicly shared something, I can easily remove it.