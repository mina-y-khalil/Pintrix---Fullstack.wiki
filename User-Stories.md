# Pintrix Feature Documentation

This page documents all user-facing features implemented in the Pintrix full-stack application, organized by category: Pins, Boards, Comments, Favorites, Labels/Tags, and Bonus Features.

---

## 🧷 Pins

### Display Pins

* Users can view a grid or list of all available pins.
* Each pin displays an image, title, and any attached labels or tags.

**Acceptance Criteria:**

* Pins must be visible to all users.
* Each pin must display essential metadata Like title and labels.

---

## 📌 Labels/Tags

### Display Labels

* Each Pin shows its associated labels/tags (e.g., "Flowers", "Chips") in the pin detail and grid view.

**Acceptance Criteria:**

* All labels are visible wherever the Pin appears.
* If a pin has no labels, the label section is omitted.

### Add Labels

* Pin owners can add one or more labels while creating or editing a pin.

**Acceptance Criteria:**

* Only logged-in owners of a PIN can add labels.
* Users can choose existing labels or create a new one.
* Changes are saved in the database and reflected immediately.

### Edit Labels

* Pin owners can update their pin's labels at any time.

**Acceptance Criteria:**

* Label edit options are only available to the owner.
* Users can add or remove labels freely.
* UI updates instantly after changes.

### Delete Labels

* Pin owners can remove labels from their own pins.
* Removing a label just detaches it from the pin (not from the system unless unused).

**Acceptance Criteria:**

* Only the owner can delete labels from their pins.
* Deleted labels no longer show on the pin.
* Changes persist in the database and UI.

### Search by Label

* Users can search for pins using a label/tag.

**Acceptance Criteria:**

* Users can type a label in the search bar or pick from a list.
* Results return all matching pins.
* If none are found: display "No Pins found for this label."

### Display Search Results

* Search results show pin image, title, and labels in grid/list view.

**Acceptance Criteria:**

* Results show all pins with the selected label.
* If no results: display "No Pins found."

---

## ⭐ Favorites

### Add/Remove Favorites

* Logged-in users can favorite or unfavorite pins.
* A visual icon indicates favorite status.

**Acceptance Criteria:**

* Favorite status is stored in the database.
* Users can view all their favorite pins in a separate section.

---

## 🧵 Boards

### Create and Manage Boards

* Users can create custom boards to organize pins.
* Pins can be added to multiple boards.

**Acceptance Criteria:**

* Boards must be associated with the logged-in user.
* Users can name, edit, and delete their boards.

---

## 💬 Comments

### Add/Edit/Delete Comments

* Logged-in users can add comments to pins.
* Users can only edit or delete their own comments.

**Acceptance Criteria:**

* Comments appear under each pin.
* Edits are reflected in real-time.

---

## ✨ Bonus Features

### Tag Search

* As covered in the label features above, users can search for pins by tags.

### Pin Display Enhancements

* Pins update live with changes to labels or content.
* Error handling for invalid label input.

---

### 📌 Note:

All changes (favorites, labels, comments) are saved in the database and immediately reflected in the user interface.
