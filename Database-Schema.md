## Database Diagram

Below is the DB Diagram for the **Pintrix** project, outlining all core tables and their relationships:

### 🔗 [View Live Diagram on dbdiagram.io](https://dbdiagram.io/d/Pintrix-6863017ff413ba350899873d)

<p align="center">
  <img src="https://redeem-innovations.com/wp-content/uploads/2025/07/Pintrix-1.png" alt="DB Diagram" />
</p>
---

### Tables Overview

### `users`

| column name     | data type | details                        |
|------------------|------------|--------------------------------|
| id               | integer    | not null, primary key          |
| username         | varchar    | not null                       |
| email            | varchar    | not null, indexed, unique      |
| hashed_password  | varchar    | not null                       |
| created_at       | timestamp  | not null, defaults to now      |
| updated_at       | timestamp  | not null, auto-updated         |

---

### `pins`

| column name  | data type | details                             |
|---------------|------------|-------------------------------------|
| id            | integer    | not null, primary key               |
| user_id       | integer    | not null, foreign key → users       |
| image_url     | varchar    | not null                            |
| title         | varchar    | not null                            |
| description   | text       |                                     |
| likes_count   | integer    | defaults to 0                       |
| created_at    | timestamp  | not null, defaults to now           |
| updated_at    | timestamp  | not null, auto-updated              |

---

### `boards`

| column name | data type | details                             |
|--------------|------------|-------------------------------------|
| id           | integer    | not null, primary key               |
| user_id      | integer    | not null, foreign key → users       |
| name         | varchar    | not null                            |
| created_at   | timestamp  | not null, defaults to now           |
| updated_at   | timestamp  | not null, auto-updated              |

---

### `board_pins` *(join table)*

| column name | data type | details                               |
|--------------|------------|---------------------------------------|
| id           | integer    | not null, primary key                 |
| board_id     | integer    | not null, foreign key → boards        |
| pin_id       | integer    | not null, foreign key → pins          |
| created_at   | timestamp  | not null, defaults to now             |
| updated_at   | timestamp  | not null, auto-updated                |

---

### `comments`

| column name | data type | details                               |
|--------------|------------|---------------------------------------|
| id           | integer    | not null, primary key                 |
| user_id      | integer    | not null, foreign key → users         |
| pin_id       | integer    | not null, foreign key → pins          |
| text         | text       | not null                              |
| created_at   | timestamp  | not null, defaults to now             |
| updated_at   | timestamp  | not null, auto-updated                |

---

### `favorites`

| column name | data type | details                               |
|--------------|------------|---------------------------------------|
| id           | integer    | not null, primary key                 |
| user_id      | integer    | not null, foreign key → users         |
| pin_id       | integer    | not null, foreign key → pins          |
| created_at   | timestamp  | not null, defaults to now             |
| updated_at   | timestamp  | not null, auto-updated                |

---

### `labels`

| column name | data type | details                   |
|--------------|------------|---------------------------|
| id           | integer    | primary key                |
| name         | varchar    | not null                   |
| created_at   | timestamp  | not null, defaults to now  |
| updated_at   | timestamp  | not null, auto-updated     |

---

### `pin_labels` *(join table)*

| column name | data type | details                               |
|--------------|------------|---------------------------------------|
| id           | integer    | not null, primary key                 |
| pin_id       | integer    | not null, foreign key → pins          |
| label_id     | integer    | not null, foreign key → labels        |
| created_at   | timestamp  | not null, defaults to now             |
| updated_at   | timestamp  | not null, auto-updated                |
