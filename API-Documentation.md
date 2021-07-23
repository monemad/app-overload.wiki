## Creating

POST `/questions/:id/answers`
- Submit an answer to a specific question which will dynamically be added to the answers list

POST `/questions/:id/comments`
- Submit an comment to a specific question which will dynamically be added to the comments list

POST `answers/:id/comments`
- Submit an comment to a specific answer which will dynamically be added to the comments list

## Updating

PUT `/questions/:id`
- Used to alter any of the question's attributes (question, details, votes, etc) with a JSON request

PUT `/answers/:id`
- Used to alter any of the answer's attributes (answer, votes, etc) with a JSON request

PUT `/comments/:id`
- Used to alter any of the comment's attributes (comment, votes, etc) with a JSON request

## Deleting

