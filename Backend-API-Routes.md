# API Routes Documentation

This web app uses the following API routes to dynamically update the page and create a single-page-app-like feel for the user for specific features.

---

## Users

**Signup**  
`POST: /api/users/`

**Login**  
`POST: /api/session/`

**Logout**  
`DELETE: /api/session/`

---

## Pins

**Get All Pins**  
`GET: /api/pins/`

**Get a Pin**  
`GET: /api/pins/:id`

**Create a Pin**  
`POST: /api/pins/`

**Update a Pin**  
`PUT: /api/pins/:id`

**Delete a Pin**  
`DELETE: /api/pins/:id`

---

## Boards

**Get All Boards**  
`GET: /api/boards/`

**Create a Board**  
`POST: /api/boards/`

**Add Pin to Board**  
`POST: /api/boards/:id/pins`

**Update a Board**  
`PUT: /api/boards/:id`

**Delete a Board**  
`DELETE: /api/boards/:id`

---

## Comments

**Get All Comments for a Pin**  
`GET: /api/pins/:pinId/comments`

**Create a Comment for a Pin**  
`POST: /api/pins/:pinId/comments`

**Update a Comment**  
`PUT: /api/comments/:commentId`

**Delete a Comment**  
`DELETE: /api/comments/:commentId`

---

## Favorites

**Get All Favorites from Current User**  
`GET: /api/favorites/current`

**Favorite a Pin**  
`POST: /api/favorites/:pinId`

**Unfavorite a Pin**  
`DELETE: /api/favorites/:pinId`
