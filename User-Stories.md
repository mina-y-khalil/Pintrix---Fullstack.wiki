# Pintrix Feature Documentation

   
                 📌 Pin Feature - User Stories

📌 Pin Features (User Stories)
1. As a user, I want to see all posted Pins in a responsive grid layout
So that I can browse through the content posted by others easily.

Feature Details:

# Pins are displayed in a grid layout that adjusts for both desktop and mobile screens.

# Each pin shows a preview image.

# When I hover over a pin image, I see the pin's title and the username of the person who posted it.

# If no pins are available, I see a message: “No Pins yet!”

Acceptance Criteria:

# Pins are fetched from the backend and shown in a grid.

# Layout is responsive and mobile-friendly.

# Pins are clickable to view more details (if implemented).

2. As a user, I want to create a new Pin with an image, title, and description
So that I can contribute my own content and organize it on my board.

Feature Details:

# I can select and upload an image from my device.

# I must provide a title (required) and can add an optional description.

# I must assign the pin to one of my boards.

# After submitting, my new pin appears on my selected board and in the main grid.

Acceptance Criteria:

# Form checks that image, title, and board are filled.

# Pin is saved to the database and linked to my user and board.

# I receive confirmation or am redirected to the new Pin or Board.

3. As a user, I want to update a Pin I created
So that I can fix mistakes or change the content as needed.

Feature Details:

# I can edit the image, title, description, or assigned board of my pin.

# Only I (as the owner) can edit my own pins.

# Any changes I make are saved and updated in the UI and database.

Acceptance Criteria:

# The edit button only appears for my own pins.

# The form is pre-filled with the pin’s current data.

# After saving, I see the updated pin details.

4. As a user, I want to delete a Pin I created
So that I can remove content I no longer want to share.

Feature Details:

# Only I (as the pin owner) can delete it.

# Deleting a pin removes it from all associated views, including the board and main grid.

# I’m asked to confirm before deletion to avoid mistakes.

Acceptance Criteria:

# Delete button only shows for my own pins.

# After I confirm, the pin is permanently removed.

# The UI updates to reflect the removal.



                  📋  Boards Feature - User Stories

📋 (BOARDS) Users should be able to view all boards on a user’s profile
User Story:

As a user, I want to view all boards on a user's profile page, so I can explore the collections they've created.

Details:

When I view someone’s profile, I should see a list or grid of all Boards they’ve created.

Each Board should display its name and a preview (e.g., cover image or number of Pins).

Clicking a Board should show its Pins.

Acceptance Criteria:

I can see all Boards a user has created on their profile.

Each Board shows a name and preview.

Boards are clickable and open their detail view.

If the user has no Boards, a message appears: “No Boards yet.”

📋 (BOARDS) Users should be able to create new boards and add/remove Pins
User Story:

As a user, I want to create new boards and organize my Pins, so I can manage and categorize my content.

Details:

I can create a new Board by entering a required name.

After creation, I can add Pins to it or remove them.

I can only add Pins that belong to me.

Acceptance Criteria:

I can create a Board with a required name.

The new Board appears in my profile immediately.

I can add and remove my Pins from the Board.

The UI updates instantly when changes are made.

📋 (BOARDS) Users should be able to update their boards
User Story:

As a user, I want to update the name of my boards, so I can correct or improve them anytime.

Details:

I can change the name of any Board I own.

Only the Board owner should have this option.

Acceptance Criteria:

I see an edit option only for Boards I own.

I can update the Board’s name.

Changes are saved and reflected immediately in the UI.

📋 (BOARDS) Users should be able to delete their boards
User Story:

As a user, I want to delete Boards I no longer need, so I can keep my profile organized.

Details:

I can delete Boards that I own.

Deleting removes the Board from my profile and unassigns Pins.

I should get a confirmation before deletion.

Acceptance Criteria:

Delete option is only available to the Board’s owner.

I receive a confirmation prompt before deletion.

The Board is removed permanently after confirming.

Pins remain in my collection but are unassigned from the Board.

The UI updates to reflect the deletion.



                  💬 Comments Feature - User Stories

📌 (COMMENTS) Users should be able to view all comments on a pin
User Story:
As a user, I want to see all the comments on a pin so I can read what others have shared about it.

Functionality:

When I'm viewing a pin's detail page, I want to see a list of all comments related to that pin.

I want each comment to show the comment text, the username of the commenter, and when it was posted.

Acceptance Criteria:

All comments for a pin appear in reverse chronological order.

Each comment displays the author’s username and timestamp.

If no comments exist, I see a message: “No comments yet.”

💬 (COMMENTS) Users should be able to create new comments on a pin
User Story:
As a logged-in user, I want to add a comment to a pin so I can share my thoughts.

Functionality:

I want to type my comment into a comment box and submit it.

I want my comment to be added to the list of existing comments.

I want to be restricted from commenting unless I’m logged in.

Acceptance Criteria:

The comment form is only visible if I'm logged in.

When I submit a comment, it gets saved to the database and shows up immediately.

My username and the time I posted should display with my comment.

✏️ (COMMENTS) Users should be able to update their comments on a pin
User Story:
As a user, I want to be able to edit comments I’ve written so I can fix mistakes or make updates.

Functionality:

I want the option to edit my own comments.

I want to be sure only I (the author) can edit my comments.

I want the timestamp to reflect when the comment was last updated.

Acceptance Criteria:

The edit option is only available for comments I’ve written.

After editing, the comment updates in the comment list.

The edited comment is saved in the database and shows the latest version.

🗑 (COMMENTS) Users should be able to delete their comment from a pin
User Story:
As a user, I want to be able to delete a comment I’ve made so I can remove things I no longer want to share.

Functionality:

I want to see a delete option for comments I wrote.

I want to be asked to confirm before the comment is deleted.

Once deleted, I want the comment to be removed from the list.

Acceptance Criteria:

Only comments I authored show a delete button.

I must confirm before my comment is removed.

The UI updates right after the deletion.



                 ❤️ Favorites Feature - User Stories

🧩 1. As a user, I want to see all Pins I have favorited, so I can revisit them easily.
Acceptance Criteria:

# I can access a "Favorites" section from my profile or the navigation bar.

# The Pins I have favorited are shown in a grid format.

# Each Pin in the grid shows its image, title, and other relevant details.

# Only my own (logged-in user’s) favorited Pins are visible.

# If I have not favorited any Pins, I see the message: "No favorites yet."

🧩 2. As a logged-in user, I want to favorite a Pin, so I can save it for later.
Acceptance Criteria:

# Each Pin has a "favorite" button (e.g., a heart icon).

# Clicking the button adds the Pin to my list of favorites in the database.

# The heart icon turns red or visually updates when the Pin is favorited.

# The favorited Pin is then visible in my "Favorites" section.

🧩 3. As a logged-in user, I want to unfavorite a Pin, so I can remove it from my favorites.
Acceptance Criteria:

# Favorited Pins display an “unfavorite” button (e.g., a red heart that turns gray/white on click).

# Clicking the unfavorite button removes the Pin from my list of favorites in the database.

# The heart icon visually updates to show the Pin is no longer favorited.

# The Pin is removed from my "Favorites" section.



               🏷️ LABEL-Bonus Feature - User Stories
🏷️ LABEL-BONUS - View Labels on Pins
User Story
As a user, I want to view all labels/tags associated with each Pin so that I can understand the category or topic of a Pin.

Tasks:

Each Pin should display its labels (e.g., "Flowers", "Chips") in both detail and grid views.

Labels should help users understand the topic of the Pin.

Acceptance Criteria:

All labels for a Pin are visible wherever the Pin is displayed.

If a Pin has no labels, no label section should be shown.

🏷️ LABEL-BONUS - Add Labels to Pins
User Story
As a user, I want to add one or more labels to Pins I own so that I can better categorize them.

Tasks:

Users should be able to select from existing labels or create new ones.

Only the owner of a Pin can add labels to it.

Acceptance Criteria:

Add label option is only available for Pins owned by the logged-in user.

Users can select existing labels or create a new label.

Added labels are saved in the database and immediately shown on the Pin.

🏷️ LABEL-BONUS - Update Labels on Pins
User Story
As a user, I want to be able to update the labels on my own Pins so that I can change or reorganize their categories at any time.

Tasks:

Users can add or remove labels from their Pins.

Only the owner of a Pin can update its labels.

Acceptance Criteria:

Update label option is only available for Pins owned by the logged-in user.

Users can add or remove labels.

Changes are saved and reflected immediately in the UI.

🏷️ LABEL-BONUS - Delete Labels from Pins
User Story
As a user, I want to delete labels from my own Pins so that I can clean up or reassign them as needed.

Tasks:

Only the owner of a Pin can delete its labels.

Deleting a label removes its association from the Pin (but not from the system if used elsewhere).

Acceptance Criteria:

Delete label option is only available for Pins owned by the logged-in user.

After deletion, the label is no longer shown on the Pin.

Changes are saved in the database and reflected in the UI.



                     🏷️ Label/Bonus Feature - User Stories
🏷️ Label Feature User Stories
As a user, I want to see all the labels/tags associated with a Pin in the Pin detail or grid view, so that I can easily identify its category or topic.

As the owner of a Pin, I want to be able to add one or more labels to my Pins when creating or editing them, so that I can organize my content better.

As the owner of a Pin, I want to be able to update (add or remove) labels on my Pins, so I can manage and change how they are categorized over time.

As the owner of a Pin, I want to remove labels from my Pins, and have the system reflect the update immediately, without deleting the label entirely if it’s used elsewhere.

🔍 Search by Label Feature User Stories
As a user, I want to search for Pins by typing or selecting a label from a list, so I can quickly find Pins in a specific category.

As a user, I want to see the search results in a grid or list format, showing each Pin’s image, title, and labels, so I can easily browse relevant Pins.