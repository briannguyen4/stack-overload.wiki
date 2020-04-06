## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash` 
+ `/login` Log in page
  + `SessionForm`
+ `/signup` Sign up page
  + `SessionForm`
+ `/questions` All questions
+ `/users/:userId` User profile page
  + `ProfileComponent`
+ `/questions/new` 
  + `QuestionForm`
+ `/answers/new` 
  + `AnswerForm`
+ `/question/:questionId`
  + `QuestionShow`
