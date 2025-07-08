# Frontend Routes – Pintrix.com

## 🔐 Auth Routes
| Page    | URL Path  | Description                  |
|---------|-----------|------------------------------|
| Signup  | `/signup` | New user registration form   |
| Login   | `/login`  | Login form                   |
| Logout  | N/A       | Handled in app (logout action and redirect)

---

## 🏠 Home / Discover
| Page         | URL Path | Description                         |
|--------------|----------|-------------------------------------|
| Home / Feed  | `/`      | Homepage feed showing all pins      |
| Explore Pins | `/pins`  | View all pins (with optional filters)

---

## 📌 Pins
| Page        | URL Path            | Description                               |
|-------------|---------------------|-------------------------------------------|
| Pin Detail  | `/pins/:pinId`      | View a single pin with comments/details   |
| Create Pin  | `/pins/new`         | Form to upload a new pin                  |
| Edit Pin    | `/pins/:pinId/edit` | Form to edit an existing pin              |

---

## 📋 Boards
| Page         | URL Path                 | Description                                |
|--------------|--------------------------|--------------------------------------------|
| User Boards  | `/users/:userId/boards`  | List all boards for a specific user        |
| Create Board | `/boards/new`            | Form to create a new board                 |
| View Board   | `/boards/:boardId`       | View pins inside a specific board          |
| Edit Board   | `/boards/:boardId/edit`  | Edit a board's title or description        |

---

## 💬 Comments
- Comments are nested within the **Pin Detail** route (`/pins/:pinId`)
- Forms for creating, editing, and deleting comments are rendered on that page

---

## ⭐ Favorites
| Page              | URL Path                  | Description                      |
|-------------------|---------------------------|----------------------------------|
| My Favorites      | `/users/:userId/favorites`| View all pins favorited by user  |

---

## 👤 User Profiles
| Page              | URL Path             | Description                              |
|-------------------|----------------------|------------------------------------------|
| My Profile        | `/profile`           | Show current user's pins and boards      |
| Other User        | `/users/:userId`     | View another user's public profile       |

---

## 🧭 Optional
| Feature          | URL Path          | Description                            |
|------------------|-------------------|----------------------------------------|
| Search Results   | `/search?q=term`  | Show pins, boards, or users by keyword |
| 404 Not Found    | `*`               | Catch-all for unknown routes           |
