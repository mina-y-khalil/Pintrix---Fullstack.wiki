## /login
### Log in page
This page displays a log in form

* `GET /login`
* `POST /login`

## /signup
This page displays a signup form.

### Sign up page
* `GET /signup`
* `POST /signup`

## /
This page displays the ten most recent Pins and their Likes, as well as a navigation bar with login/signup or logout buttons. Each Pin has an update and delete button if it belongs to the currently logged in user. Logged in users can Like the Pins on this page.

* `GET /`
* `POST /pins/:id/likes`
* `DELETE /pins/:id/likes`

## `/pins`
This page displays a form with which a logged in user can craft a new Pin, as well as a navigation bar with login/signup or logout buttons.

* `POST /pins`
## `/pins/:id`
This page displays individual Pins with associated Comments and Likes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Pin, this page also displays an update and delete button. Logged in users can Like the Pin and Comments on this page, and can post Comments. The logged in owners of those Comments can update or delete them.

* `GET /pins/:id`
* `POST /pins/:id/likes`
* `DELETE /pins/:id/likes`
* `POST /pins/:id/comments`
* `DELETE /pins/:id/comments`