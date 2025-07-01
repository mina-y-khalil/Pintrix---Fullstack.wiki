This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
* A logged in user may delete one of their own FauxComments, removing it from the list of visible FauxComments without causing a refresh/redirect.

* `DELETE /api/fauxcomments/:id`


## Likes
* A logged in user can FauxLike or FauxUnlike a FauxTweet or FauxComment with visible confirmation without causing a refresh/redirect.

* `POST /api/pins/:id/likes`
* `POST /api/comments/:id/likes`
* `DELETE /api/likes/:id/likes`
* `DELETE /api/comments/:id/likes`