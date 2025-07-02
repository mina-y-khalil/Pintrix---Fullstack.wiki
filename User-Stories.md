# 📌 Pintrix Feature Documentation

---

## 📌 Pin Features – User Stories

### 1. View All Pins in Grid Layout

**User Story:**
As a user, I want to see all posted Pins in a responsive grid layout so that I can browse through the content posted by others easily.

**Feature Details:**

* Pins are displayed in a grid layout that adjusts for both desktop and mobile screens.
* Each pin shows a preview image.
* When I hover over a pin image, I see the pin's title and the username of the person who posted it.
* If no pins are available, I see a message: “No Pins yet!”

**Acceptance Criteria:**

1. Pins are fetched from the backend and shown in a grid.
2. Layout is responsive and mobile-friendly.
3. Pins are clickable to view more details (if implemented).

### 2. Create a New Pin

**User Story:**
As a user, I want to create a new Pin with an image, title, and description so that I can contribute my own content and organize it on my board.

**Feature Details:**

* I can select and upload an image from my device.
* I must provide a title (required) and can add an optional description.
* I must assign the pin to one of my boards.
* After submitting, my new pin appears on my selected board and in the main grid.

**Acceptance Criteria:**

1. Form checks that image, title, and board are filled.
2. Pin is saved to the database and linked to my user and board.
3. I receive confirmation or am redirected to the new Pin or Board.

### 3. Update a Pin

**User Story:**
As a user, I want to update a Pin I created so that I can fix mistakes or change the content as needed.

**Feature Details:**

* I can edit the image, title, description, or assigned board of my pin.
* Only I (as the owner) can edit my own pins.
* Any changes I make are saved and updated in the UI and database.

**Acceptance Criteria:**

1. The edit button only appears for my own pins.
2. The form is pre-filled with the pin’s current data.
3. After saving, I see the updated pin details.

### 4. Delete a Pin

**User Story:**
As a user, I want to delete a Pin I created so that I can remove content I no longer want to share.

**Feature Details:**

* Only I (as the pin owner) can delete it.
* Deleting a pin removes it from all associated views, including the board and main grid.
* I’m asked to confirm before deletion to avoid mistakes.

**Acceptance Criteria:**

1. Delete button only shows for my own pins.
2. After I confirm, the pin is permanently removed.
3. The UI updates to reflect the removal.

---

## 📋 Board Features – User Stories

### 5. View Boards on Profile

**User Story:**
As a user, I want to view all boards on a user's profile page so I can explore the collections they've created.

**Acceptance Criteria:**

1. I can see all Boards a user has created on their profile.
2. Each Board shows a name and preview.
3. Boards are clickable and open their detail view.
4. If the user has no Boards, a message appears: “No Boards yet.”

### 6. Create Boards & Add/Remove Pins

**User Story:**
As a user, I want to create new boards and organize my Pins so I can manage and categorize my content.

**Acceptance Criteria:**

1. I can create a Board with a required name.
2. The new Board appears in my profile immediately.
3. I can add and remove my Pins from the Board.
4. The UI updates instantly when changes are made.

### 7. Update Boards

**User Story:**
As a user, I want to update the name of my boards so I can correct or improve them anytime.

**Acceptance Criteria:**

1. I see an edit option only for Boards I own.
2. I can update the Board’s name.
3. Changes are saved and reflected immediately in the UI.

### 8. Delete Boards

**User Story:**
As a user, I want to delete Boards I no longer need so I can keep my profile organized.

**Acceptance Criteria:**

1. Delete option is only available to the Board’s owner.
2. I receive a confirmation prompt before deletion.
3. The Board is removed permanently after confirming.
4. Pins remain in my collection but are unassigned from the Board.
5. The UI updates to reflect the deletion.

---

## 💬 Comment Features – User Stories

### 9. View Comments on Pins

**User Story:**
As a user, I want to see all the comments on a pin so I can read what others have shared about it.

**Acceptance Criteria:**

1. All comments for a pin appear in reverse chronological order.
2. Each comment displays the author’s username and timestamp.
3. If no comments exist, I see a message: “No comments yet.”

### 10. Create a Comment

**User Story:**
As a logged-in user, I want to add a comment to a pin so I can share my thoughts.

**Acceptance Criteria:**

1. The comment form is only visible if I'm logged in.
2. When I submit a comment, it gets saved to the database and shows up immediately.
3. My username and the time I posted should display with my comment.

### 11. Update a Comment

**User Story:**
As a user, I want to be able to edit comments I’ve written so I can fix mistakes or make updates.

**Acceptance Criteria:**

1. The edit option is only available for comments I’ve written.
2. After editing, the comment updates in the comment list.
3. The edited comment is saved in the database and shows the latest version.

### 12. Delete a Comment

**User Story:**
As a user, I want to be able to delete a comment I’ve made so I can remove things I no longer want to share.

**Acceptance Criteria:**

1. Only comments I authored show a delete button.
2. I must confirm before my comment is removed.
3. The UI updates right after the deletion.

---

## ❤️ Favorites Feature – User Stories

### 13. View Favorited Pins

**User Story:**
As a user, I want to see all Pins I have favorited so I can revisit them easily.

**Acceptance Criteria:**

1. I can access a "Favorites" section from my profile or the navigation bar.
2. The Pins I have favorited are shown in a grid format.
3. Each Pin in the grid shows its image, title, and other relevant details.
4. Only my own (logged-in user’s) favorited Pins are visible.
5. If I have not favorited any Pins, I see the message: "No favorites yet."

### 14. Favorite a Pin

**User Story:**
As a logged-in user, I want to favorite a Pin so I can save it for later.

**Acceptance Criteria:**

1. Each Pin has a "favorite" button (e.g., a heart icon).
2. Clicking the button adds the Pin to my list of favorites in the database.
3. The heart icon turns red or visually updates when the Pin is favorited.
4. The favorited Pin is then visible in my "Favorites" section.

### 15. Unfavorite a Pin

**User Story:**
As a logged-in user, I want to unfavorite a Pin so I can remove it from my favorites.

**Acceptance Criteria:**

1. Favorited Pins display an “unfavorite” button.
2. Clicking the unfavorite button removes the Pin from my list of favorites in the database.
3. The heart icon visually updates.
4. The Pin is removed from my "Favorites" section.

---

## 🏷️ Label Feature – Bonus User Stories

### 16. View Labels on Pins

**User Story:**
As a user, I want to view all labels/tags associated with each Pin so that I can understand the category or topic of a Pin.

**Acceptance Criteria:**

1. All labels for a Pin are visible wherever the Pin is displayed.
2. If a Pin has no labels, no label section should be shown.

### 17. Add Labels to Pins

**User Story:**
As a user, I want to add one or more labels to Pins I own so that I can better categorize them.

**Acceptance Criteria:**

1. Add label option is only available for Pins owned by the logged-in user.
2. Users can select existing labels or create a new label.
3. Added labels are saved in the database and immediately shown on the Pin.

### 18. Update Labels on Pins

**User Story:**
As a user, I want to be able to update the labels on my own Pins so that I can change or reorganize their categories at any time.

**Acceptance Criteria:**

1. Update label option is only available for Pins owned by the logged-in user.
2. Users can add or remove labels.
3. Changes are saved and reflected immediately in the UI.

### 19. Delete Labels from Pins

**User Story:**
As a user, I want to delete labels from my own Pins so that I can clean up or reassign them as needed.

**Acceptance Criteria:**

1. Delete label option is only available for Pins owned by the logged-in user.
2. After deletion, the label is no longer shown on the Pin.
3. Changes are saved in the database and reflected in the UI.

---

## 🔍 Search by Label – Bonus User Stories

### 20. Search Pins by Label

**User Story:**
As a user, I want to search for Pins by typing or selecting a label from a list so I can quickly find Pins in a specific category.

**Acceptance Criteria:**

1. Users can search Pins by label.
2. Only Pins with the selected label are shown in the results.
3. If no Pins match the label, display a message: "No Pins found for this label."

### 21. View Results of Search

**User Story:**
As a user, I want to see the search results in a grid or list format, showing each Pin’s image, title, and labels so I can easily browse relevant Pins.

**Acceptance Criteria:**

1. All Pins matching the search label are displayed.
2. Results update immediately after a search is performed.
3. If there are no results, display a message: "No Pins found."

---

## 📝 Registration – User Stories

### 22. Sign Up for a New Account

**User Story:**
As a visitor, I want to create an account using my email, username, and password so that I can start using the platform and posting content.

**Acceptance Criteria:**

1. I can access a "Sign Up" button from the navigation bar.
2. Clicking "Sign Up" brings up a registration form with fields for email, username, and password.
3. The form validates that:

   * The email is in a valid format.
   * The password meets security requirements.
   * The username is unique.
4. If all validations pass, my account is created and I’m automatically logged in.
5. After successful signup, I am redirected to my homepage or profile page.
6. If the email or username already exists, I see a helpful error message.

---

## 🔐 Authentication – User Stories

### 23. Log In to My Account

**User Story:**
As a returning user, I want to log in with my email and password so I can access my account and saved content.

**Acceptance Criteria:**

1. I can click on a "Log In" button in the navigation bar.
2. A login form appears asking for my email and password.
3. If my credentials are correct, I am logged in and redirected to my homepage or profile.
4. If my credentials are incorrect, I see an error message explaining the issue.
5. Once logged in, the navigation bar updates to show my profile and logout options.

### 24. Log Out of My Account

**User Story:**
As a logged-in user, I want to securely log out so that my session ends and others cannot access my account.

**Acceptance Criteria:**

1. When logged in, I see a "Log Out" option in the navigation bar or dropdown.
2. Clicking "Log Out" ends my session and redirects me to the homepage or login page.
3. The navigation bar updates to remove profile-specific links and show “Log In” and “Sign Up” options again.

---

## 🤖 Demo & Reset Password (Bonus)

### 25. Demo User Login

**User Story:**
As a visitor, I want to use a Demo User login so that I can try out the app without creating a full account.

**Acceptance Criteria:**

1. A "Demo User" button is visible on the login screen.
2. Clicking it logs me in with a predefined demo account.
3. I am redirected to the homepage or profile as the demo user.

### 26. Reset Forgotten Password

**User Story:**
As a user, I want to reset my password if I forget it so that I can regain access to my account.

**Acceptance Criteria:**

1. I can click a “Forgot Password?” link on the login page.
2. I enter my email and receive instructions via email to reset my password.
3. I can set a new password and log in again.
