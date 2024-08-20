## Functional Requirements

- An authorized person should be able to create poll or survey questions with multiple choices and a specified start and end date (the polling period).
- Authenticated users should be able to submit a response to any poll question during the polling period.
- A user should be able to revisit a poll page to view his/her response, and can change it during the polling period.
- No responses or change to a response are allowed after a poll's end date.
- Poll questions are not visible before a poll's starting date.
- Anyone should be able to view the results of a poll question at any time after the starting date.
- Voting may be restricted to people with a KU login.

## Nonfunctional Requirements

- Written in Python.
- Use the Django web framework.
- The application should be portable and able to run on Windows, Linux, and MacOS.