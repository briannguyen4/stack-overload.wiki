# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` DIsplay all users
+ `GET /api/users/:id` User profiles 
+ `POST /api/users` (#create) User signup page

### `session`
+ `POST /api/session` (session#create) User login
+ `DELETE /api/session` (session#destroy) User logout

### `questions`
+ `GET /api/questions` Display all questions
+ `GET /api/questions/:id` Question page with affiliated answers, comments, votes
+ `POST /api/questions` Create a question
+ `PATCH /api/questions/:id` Updating a question
+ `DELETE /api/questions/:id` Deleting a question

### `answers`
+ `POST /api/answer` Create an answer
+ `PATCH /api/answer/:id` Updating an answer
+ `DELETE /api/answer/:id` Deleting an answer
  - Answers do not need to be read individually

### `comments`
+ `POST /api/comments` Creating a comment
+ `DELETE /api/comments/:id` Deleting a comment
+ `PATCH /api/comments/:id` Updating a comment

### `votes`
+ `POST /api/votes` Cast a vote
  
+ `DELETE /api/votes/#id` Remove vote
