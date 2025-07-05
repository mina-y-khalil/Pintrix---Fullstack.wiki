This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* A user can Signup, Login, or Logout of the website

* Signup
* `POST: /api/users/`

Login
* `POST: /api/session/`

Logout
`DELETE: /api/session/`


## Likes
* A logged in user can Like or Unlike a Pin or Comment with visible confirmation without causing a refresh/redirect.

* `POST /api/pins/:id/likes`
* `POST /api/comments/:id/likes`
* `DELETE /api/likes/:id/likes`
* `DELETE /api/comments/:id/likes`