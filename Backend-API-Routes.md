# Flask Routes

# API Routes Documentation

This web app uses the following API routes to dynamically update the page and create a single-page-app-like feel for the user for specific features.

---

## Users

**Signup**  
`POST: /api/users/`  
Creates a new user account and logs the user in.

**Login**  
`POST: /api/session/`  
Logs in an existing user with valid credentials.

**Logout**  
`DELETE: /api/session/`  
Logs out the currently logged-in user.

---

## Pins

**Get All Pins**  
`GET: /api/pins/`  
Fetches all pins from the database.

**Get a Pin**  
`GET: /api/pins/:id`  
Fetches the details of a specific pin by ID.

**Create a Pin**  
`POST: /api/pins/`  
Creates a new pin and adds it to the database.

**Update a Pin**  
`PUT: /api/pins/:id`  
Edits the information of an existing pin.

**Delete a Pin**  
`DELETE: /api/pins/:id`  
Deletes a specific pin from the database.

---

## Boards

**Get All Boards**  
`GET: /api/boards/`  
Retrieves all boards for the current user.

**Create a Board**  
`POST: /api/boards/`  
Creates a new board for the current user.

**Add Pin to Board**  
`POST: /api/boards/:id/pins`  
Adds a specific pin to a board by ID.

**Update a Board**  
`PUT: /api/boards/:id`  
Updates the title or description of a board.

**Delete a Board**  
`DELETE: /api/boards/:id`  
Deletes a board and all pin associations.

---

## Comments

**Get All Comments for a Pin**  
`GET: /api/pins/:pinId/comments`  
Retrieves all comments for a specific pin.

**Create a Comment for a Pin**  
`POST: /api/pins/:pinId/comments`  
Adds a new comment to a specific pin.

**Update a Comment**  
`PUT: /api/comments/:commentId`  
Updates the text of an existing comment.

**Delete a Comment**  
`DELETE: /api/comments/:commentId`  
Deletes a specific comment.

---

## Favorites

**Get All Favorites from Current User**  
`GET: /api/favorites/current`  
Fetches all pins the current user has favorited.

**Favorite a Pin**  
`POST: /api/favorites/:pinId`  
Favorites a specific pin for the current user.

**Unfavorite a Pin**  
`DELETE: /api/favorites/:pinId`  
Removes a pin from the user's favorites.





