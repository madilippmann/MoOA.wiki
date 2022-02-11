# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app feel for the user for certain features.

## Comments
* A logged in user may add, change or delete a comment and have changes applied without causing a refresh/redirect.

  * **POST**: /api/posts/:id/comments
  * **PATCH**: /api/comments/:id
  * **DELETE**: /api/comments/:id


## Likes
* A logged in user can _Like_ or _Unlike_ a **Post** with a visible confirmation without causing a refresh/redirect.

  * **POST**: /api/posts/:id/likes
  * **DELETE**: /api/posts/:id/likes

## Follows
* A logged in user can follow or unfollow another user with a visible confirmation without causing a refresh/redirect.

  * **POST**: /api/:username/follow
  * **DELETE**: /api/:username/follow