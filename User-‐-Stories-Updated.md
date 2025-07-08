📌 **Pintrix Feature Documentation**

---

## 📌 Pin Features – User Stories

### 1.1 View All Pins in Grid Layout

**User Story:** I want to see all posted Pins in a responsive grid layout so I can browse content easily.

**Feature Details:**

* Pins are displayed in a grid layout that adjusts for both desktop and mobile screens.
* Each pin shows a preview image.
* When I hover over a pin image, I see the pin's title and the username of the person who posted it.
* If no pins are available, I see a message: “No Pins yet!”

**Acceptance Criteria:**

* Pins are fetched from the backend and shown in a grid.
* Pins are clickable to view more details (if implemented).

### 1.2 Create a New Pin

**User Story:** I want to create a new Pin with an image, title, and description so I can contribute content.

**Feature Details:**

* I can select and upload an image from my device.
* I must provide a title (required) and can add an optional description.
* I must assign the pin to one of my boards.
* After submitting, my new pin appears on my selected board and in the main grid.

**Acceptance Criteria:**

* Form checks that image, title, and board are filled.
* Pin is saved to the database and linked to my user and board.
* I receive confirmation or am redirected to the new Pin or Board.

### 1.3 Update a Pin

**User Story:** I want to update a Pin I created so I can fix mistakes or change the content.

**Feature Details:**

* I can edit the image, title, description, or assigned board of my pin.
* Only I (as the owner) can edit my own pins.
* Any changes I make are saved and updated in the UI and database.

**Acceptance Criteria:**

* The edit button only appears for my own pins.
* The form is pre-filled with the pin’s current data.
* After saving, I see the updated pin details.

### 1.4 Delete a Pin

**User Story:** I want to delete a Pin I created so I can remove content I no longer want to share.

**Feature Details:**

* Only I (as the pin owner) can delete it.
* Deleting a pin removes it from all associated views.
* I’m asked to confirm before deletion.

**Acceptance Criteria:**

* Delete button only shows for my own pins.
* After I confirm, the pin is permanently removed.
* The UI updates to reflect the removal.

----

📋 Board Features – User Stories
5. View Boards on Profile
User Story: As a user, I want to view all boards on a user's profile page so I can explore the collections they've created.

Acceptance Criteria:

I can see all Boards a user has created on their profile.
Each Board shows a name and preview.
Boards are clickable and open their detail view.
If the user has no Boards, a message appears: “No Boards yet.”
6. Create Boards & Add/Remove Pins
User Story: As a user, I want to create new boards and organize my Pins so I can manage and categorize my content.

Acceptance Criteria:

I can create a Board with a required name.
The new Board appears in my profile immediately.
I can add and remove my Pins from the Board.
The UI updates instantly when changes are made.
7. Update Boards
User Story: As a user, I want to update the name of my boards so I can correct or improve them anytime.

Acceptance Criteria:

I see an edit option only for Boards I own.
I can update the Board’s name.
Changes are saved and reflected immediately in the UI.
8. Delete Boards
User Story: As a user, I want to delete Boards I no longer need so I can keep my profile organized.

Acceptance Criteria:

Delete option is only available to the Board’s owner.
I receive a confirmation prompt before deletion.
The Board is removed permanently after confirming.
Pins remain in my collection but are unassigned from the Board.
The UI updates to reflect the deletion.

----


💬 Comment Features – User Stories
9. View Comments on Pins
User Story: As a user, I want to see all the comments on a pin so I can read what others have shared about it.

Acceptance Criteria:

All comments for a pin appear in reverse chronological order.
Each comment displays the author’s username and timestamp.
If no comments exist, I see a message: “No comments yet.”
10. Create a Comment
User Story: As a logged-in user, I want to add a comment to a pin so I can share my thoughts.

Acceptance Criteria:

The comment form is only visible if I'm logged in.
When I submit a comment, it gets saved to the database and shows up immediately.
My username and the time I posted should display with my comment.
11. Update a Comment
User Story: As a user, I want to be able to edit comments I’ve written so I can fix mistakes or make updates.

Acceptance Criteria:

The edit option is only available for comments I’ve written.
After editing, the comment updates in the comment list.
The edited comment is saved in the database and shows the latest version.
12. Delete a Comment
User Story: As a user, I want to be able to delete a comment I’ve made so I can remove things I no longer want to share.

Acceptance Criteria:

Only comments I authored show a delete button.
I must confirm before my comment is removed.
The UI updates right after the deletion.

---

## 2. ❤️ Favorites Feature – User Stories

### 2.1 View Favorited Pins

**User Story:** I want to see all Pins I have favorited so I can revisit them easily.

**Acceptance Criteria:**

* I can access a "Favorites" section from my profile or the navigation bar.
* The Pins I have favorited are shown in a grid format.
* Each Pin in the grid shows its image, title, and other relevant details.
* Only my own (logged-in user’s) favorited Pins are visible.
* If I have not favorited any Pins, I see the message: "No favorites yet."

### 2.2 Favorite a Pin

**User Story:** I want to favorite a Pin so I can save it for later.

**Acceptance Criteria:**

* Each Pin has a "favorite" button (e.g., a heart icon).
* Clicking the button adds the Pin to my list of favorites in the database.
* The heart icon turns red or visually updates when the Pin is favorited.
* The favorited Pin is then visible in my "Favorites" section.

### 2.3 Unfavorite a Pin

**User Story:** I want to unfavorite a Pin so I can remove it from my favorites.

**Acceptance Criteria:**

* Favorited Pins display an “unfavorite” button.
* Clicking the unfavorite button removes the Pin from my list of favorites in the database.
* The heart icon visually updates.
* The Pin is removed from my "Favorites" section.

---

## 3. 📝 Registration – User Stories

### 3.1 Sign Up for a New Account

**User Story:** I want to create an account using my email, username, and password so I can start using the platform and posting content.

**Acceptance Criteria:**

* I can access a "Sign Up" button from the navigation bar.
* Clicking "Sign Up" brings up a registration form with fields for email, username, and password.
* The form validates that:

  * The email is in a valid format.
  * The password meets security requirements.
  * The username is unique.
* If all validations pass, my account is created and I’m automatically logged in.
* After successful signup, I am redirected to my homepage or profile page.
* If the email or username already exists, I see a helpful error message.

---

## 4. 🔐 Authentication – User Stories

### 4.1 Log In to My Account

**User Story:** I want to log in with my email and password so I can access my account and saved content.

**Acceptance Criteria:**

* I can click on a "Log In" button in the navigation bar.
* A login form appears asking for my email and password.
* If my credentials are correct, I am logged in and redirected to my homepage or profile.
* If my credentials are incorrect, I see an error message explaining the issue.
* Once logged in, the navigation bar updates to show my profile and logout options.

### 4.2 Log Out of My Account

**User Story:** I want to securely log out so that my session ends and others cannot access my account.

**Acceptance Criteria:**

* When logged in, I see a "Log Out" option in the navigation bar or dropdown.
* Clicking "Log Out" ends my session and redirects me to the homepage or login page.
* The navigation bar updates to remove profile-specific links and show “Log In” and “Sign Up” options again.

---

## 5. 👤 Demo User Login – Required Feature

### 5.1 Demo User Login

**User Story:** I want to use a Demo User login so I can try out the app without creating a full account.

**Feature Details:**

* A "Demo User" button appears on the login screen.
* Clicking it logs me in as a predefined demo user.
* I am redirected to the homepage or profile page.

**Acceptance Criteria:**

* Demo user credentials are seeded in the database.
* Clicking the button automatically authenticates and logs the user in.
* The navigation bar updates to reflect a logged-in state.

---

## 6. 🔁 Reset Forgotten Password – User Story (Detailed)

### 6.1 Reset Forgotten Password

**User Story:** I want a secure and simple way to reset my password so I can regain access to my account.

**Feature Details:**

* The login page shows a "Forgot Password?" link below the login form.
* Clicking the link takes the user to a password reset request form.
* The user enters their registered email address.
* If the email is found:

  * A secure reset link is sent to the user’s inbox (or a one-time code if implemented).
  * The user clicks the link (or enters the code), which opens a form to set a new password.
* Once a new password is submitted:

  * The user's old password is replaced with the new one.
  * The user is automatically logged in (or redirected to log in with the new password).

**Acceptance Criteria:**

* "Forgot Password?" link is clearly visible on the login page.
* The reset process only works for registered users (emails already in the system).
* An error message appears if the entered email is not found.
* Password reset links (or codes) expire after a set time for security.
* The new password must meet security requirements (e.g., min 8 characters).
* After successful reset, the user can log in with the new password.
* The process is secure—no passwords are ever shown or sent via email.
