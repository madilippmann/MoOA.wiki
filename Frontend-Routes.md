
## /login
Log in page
This page displays a log in form.

* GET /login
* POST /login


## /signup
This page displays a signup form.

### Sign up page
* GET /signup
* POST /signup

## /

This page displays the post feed of the most recent 16-25 posts. Both registered and unregistered users can access individual posts by clicking on a post displayed in the feed.

* GET /


## /:username

This page would would display a user's profile gallery page

* GET /:username


## /posts 

This page is a form for the logged in user to create a new post. 

* GET /posts (displays form to create new post)
* POST /posts (submit to create new post)


## /posts/:id

This page displays a specific post. If that specific post belongs to the logged in user, there will be an edit post button and a delete post button. Logged in users can like and comment on this page. 

* GET /posts/:postId (display's post's page)
* POST /posts/:postId (editing post)

## /posts/:id/edit

This page displays the form where a user can edit a post's details.

* GET /posts/:postId/edit 
* POST /posts/:postId/edit

## /posts/:id/delete

This form is submitted by clicking the delete button on the post's page.

* POST /posts/:id/delete


## _**BONUS**_


## /:username/edit

This form allows a user to change their profile picture, first name, last name, email, or password. 

* GET /:username/edit
* POST /:username/edit



