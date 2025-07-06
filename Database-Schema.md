## Database Diagram

Below is the DB Diagram for the **Pintrix** project, outlining all core tables and their relationships:

### 🔗 [View Live Diagram on dbdiagram.io](https://dbdiagram.io/d/Pintrix-6863017ff413ba350899873d)

<p align="center">
  <img src="https://redeem-innovations.com/wp-content/uploads/2025/07/Pintrix-database-diagram_Page_2.jpg" alt="DB Diagram" />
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

---

### `pins`

| column name | data type | details                      |
|--------------|------------|------------------------------|
| id           | integer    | not null, primary key        |
| user_id      | integer    | not null, foreign key → users |
| image_url    | varchar    | not null                     |
| title        | varchar    | not null                     |
| description  | text       |                              |
| link         | varchar    |                              |

---

### `boards`

| column name | data type | details                      |
|--------------|------------|------------------------------|
| id           | integer    | not null, primary key        |
| user_id      | integer    | not null, foreign key → users |
| name         | varchar    | not null                     |

---

### `board_pins` *(join table)*

| column name | data type | details                      |
|--------------|------------|------------------------------|
| id           | integer    | not null, primary key        |
| board_id     | integer    | not null, foreign key → boards |
| pin_id       | integer    | not null, foreign key → pins  |

---

### `comments`

| column name | data type | details                       |
|--------------|------------|-------------------------------|
| id           | integer    | not null, primary key         |
| user_id      | integer    | not null, foreign key → users  |
| pin_id       | integer    | not null, foreign key → pins   |
| text         | text       | not null                      |

---

### `favorites`

| column name | data type | details                       |
|--------------|------------|-------------------------------|
| id           | integer    | not null, primary key         |
| user_id      | integer    | not null, foreign key → users  |
| pin_id       | integer    | not null, foreign key → pins   |

---

### `labels`

| column name | data type | details         |
|--------------|------------|-----------------|
| id           | integer    | primary key      |
| name         | varchar    | not null         |

---

### `pin_labels` *(join table)*

| column name | data type | details                      |
|--------------|------------|------------------------------|
| id           | integer    | not null, primary key        |
| pin_id       | integer    | not null, foreign key → pins |
| label_id     | integer    | not null, foreign key → labels |
