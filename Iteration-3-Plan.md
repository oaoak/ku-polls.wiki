## Goal
To enhance the polling application by implementing user authentication, ensuring only authenticated users can vote or change their votes, and providing clear visual confirmation of voting actions. The iteration also aims to improve user experience through consistent UI design, log key events such as user login, logout, and vote submissions, and update project documentation and testing practices to align with the new features and requirements.

## Features
### User Authentication:
 - Only authenticated users can submit or change their votes.
 - Users can log in and log out, with corresponding links on all web pages.
 - Display a message confirming a user's vote submission.

### Voting Mechanics:

 - Ensure users have only one vote per poll.
 - Allow users to change their vote during the voting period, with their new vote replacing the old one.
 - Show the user's previous vote when they revisit a poll (e.g., with a pre-selected radio button).

### Logging:

 - Log important events such as user login, logout, failed login attempts, and vote submissions.
 - Include user IP addresses in login/logout logs.

### UI Consistency:

 - Display "Login" or "Logout" links in a common header or sidebar across all pages.

## Milestone
1. Implement basic user authentication and voting restrictions.
2. Implement logging of key events and refine UI consistency.
3. Update project documentation and finalize testing.

## Acceptance Criteria
1. Only authenticated users can vote, and they can change their votes during the voting period.
2. A message confirming the vote is displayed to the user upon submission.
3. "Login" or "Logout" links appear consistently across all pages. 
4. All project documentation is updated, including the domain model, development plan, and requirements.

## Tasks
All tasks were recorded on the [Project Board for Iteration 3](https://github.com/users/oaoak/projects/3/views/1).