## Database Diagram

Below is the DB Diagram for the **Pintrix** project, outlining all core tables and their relationships:

### 🔗 [View Live Diagram on dbdiagram.io](https://dbdiagram.io/d/Pintrix-6863017ff413ba350899873d)

<p align="center">
  <img src="https://redeem-innovations.com/wp-content/uploads/2025/07/Pintrix-database-diagram_Page_2.jpg" alt="DB Diagram" />
</p>

---

### Tables Overview

#### **users**
- `id` (int) – Primary Key  
- `username` (varchar)  
- `email` (varchar)  
- `hashed_password` (varchar)  

#### **pins**
- `id` (int) – Primary Key  
- `user_id` (int) – Foreign Key → users  
- `image_url` (varchar)  
- `title` (varchar)  
- `description` (text)  
- `link` (varchar)  

#### **boards**
- `id` (int) – Primary Key  
- `user_id` (int) – Foreign Key → users  
- `name` (varchar)  

#### **board_pins** (join table)
- `id` (int) – Primary Key  
- `board_id` (int) – Foreign Key → boards  
- `pin_id` (int) – Foreign Key → pins  

#### **comments**
- `id` (int) – Primary Key  
- `user_id` (int) – Foreign Key → users  
- `pin_id` (int) – Foreign Key → pins  
- `text` (text)  

#### **favorites**
- `id` (int) – Primary Key  
- `user_id` (int) – Foreign Key → users  
- `pin_id` (int) – Foreign Key → pins  

#### **labels**
- `id` (int) – Primary Key  
- `name` (varchar)  

#### **pin_labels** (join table)
- `id` (int) – Primary Key  
- `pin_id` (int) – Foreign Key → pins  
- `label_id` (int) – Foreign Key → labels  
