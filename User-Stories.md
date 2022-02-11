## Sign Up

_**As an unregistered user, I want to be able to sign up for the website via a sign-up form.**_

* When I'm on the /signup page:
     * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.

* When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.


## Log in
_**As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.**_
* When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-in form.
        * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.

## Demo User / Public
_**As an unregistered and unauthorized user, I would like an easy-to-find demo user button on both the /signup and /login pages that allows me to visit the site as a guest without signing up or logging in.**_
* When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionalities of posting, commenting, and liking without needing to create credentials.     


## Log Out
_**As a logged in user, I want to log out via an easy to find log out button on the side bar.**_
* While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent posts.
        * So that I can easily log out to keep my information secure.

## Posts
Create posts
_**As a logged in user, I want to be able to create new posts.**_

* When I'm on the /posts/create page:
    * I can submit a new post containing an image of my art, the title of the work, and a description of the work.
        * So that I can share my artwork to the user base.

## Viewing Posts
_**As a logged in or logged out user, I want to be able to view a selection of the most recent posts.**_

* When I'm on the / page:
    * I can view the 20 most recently posted posts.
        * So that I can view new artwork.

_**As a logged in or logged out user, I want to be able to view a specific post and its associated comments and likes.**_

* When I'm on the /posts/:id page:
    * I can view the content of the Post, as well as the associated comments and likes.
        * So that I can read and interact with the thoughts of other users, and add my own thoughts in the comments.

## Updating Posts
_**As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post on the post's page.**_
* When I'm on /posts/:id/edit page:
    * I can make changes to the posts I have created through a form prefilled with the post's current data.
        * So that I can fix any errors I make in my posts.

## Deleting Posts
_**As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post on the post's page.**_

* When I'm on the /posts/:id page of a post that I created:
    * I can click "Delete" to permanently delete a post I have posted.
        * So that when I realize I shouldn't have publicly shared something, I can easily remove it.

## Liking posts
_**As a logged in user, I want to be able to like other users posts by clicking a Like button associated with the post on the post's page.**_

* When I'm on the /posts/:id pages:
    * I can click "Like" to like a post.
        * So that a user can be notified that I like their post.

## Commenting on Posts
_**As a logged in user, I want to be able to comment on a post by entering text and submitting it on a particular post**_

* When I'm on the /posts/:id page:
    * I can click "Submit" to post a comment that I have made on to a user's post
        * So that I can engage in a discussion about the particular post.

* When I'm on the /comments/:id page:
    * I can edit my comment.
        So that I can change an existing comment.

* When I'm on the /comments/:id page:
    * I can hit a "Delete" button to remove my comment altogether.
        So that I can remove comments that I no longer want to have visible.

## Following 
_**As a logged in user, I want to be able to follow another user**_

* When I'm on the /:username and /posts/:id pages:
    * I can click "Follow" in order to follow that user.
        * So that I can follow my favorite artists.