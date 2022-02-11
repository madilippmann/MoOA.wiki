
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


## /posts/create 

This page is a form for the logged in user to create a new post. 

* GET /posts/create 
* POST /posts


## /posts/:id

This page displays a specific post. If that specific post belongs to the logged in user, there will be an edit post button and a delete post button. Logged in users can like and comment on this page. 

* GET /posts/:id
* GET /posts/:id/edit 
* POST /posts/:id
* POST /posts/:id/delete


## /posts/:id/edit

This page displays the form where a user can edit a post's details.

* GET /posts/:id/edit 
* POST /posts/:id/edit


## /posts/:id/comments
A logged in user may add, change or delete a comment. Selecting the edit comment option will allow the owner of the comment to be directed to a form to edit the comment.

* **POST**: /posts/:id/comments    
   * _(New comment)_

* **GET**: /comments/:id           
   * _(Edit comment form)_

* **POST**: /comments/:id          
   * _(Edit comment)_

* **POST**: /comments/:id/delete   
   * _(Delete comment)_


## _**BONUS**_


## /:username/edit

This form allows a user to change their profile picture, first name, last name, email, or password. 

* GET /:username/edit
* POST /:username/edit



