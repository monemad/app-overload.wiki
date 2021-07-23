## Users
  ### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
    - I would like the website to log me in upon successful completion of the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Log in
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
When I'm on the `/login` page:
  - I would like to be able to enter my email and password on a clearly laid out form.
  - I would like the website to log me in upon successful completion of the log-in form.
    - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.
### Demo User
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log me in and allow me access as a normal user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
  - As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
While on any page of the site:
    - I can log out of my account and be redirected to a page displaying recent Questions.
      - So that I can easily log out to keep my information secure.

## Questions
### Create Question
  - As a logged in user, i would like to be able to post new Questions
     - When i'm on the `/new-question` page:
        - I would like to be directed to a for
          - Were i can input the question, clarifying details or select tags* which pertain to the question (add new tags)*
### Viewing Questions
  - As a logged in or logged out user, i would like to be able to view a selection of the most popular questions
    - When i'm on the `/` (home) page
      - I can view the ten questions with the highest votes
        - So that i can click on a question and read the answers and comments on that question
    - When i'm on the `/questions` page
      - I can view the ten most recent questions
        - So that i can click on a question and read the answers and comments on that question
    - I can search for a question by details or by tag*
      - I can view the ten most popular questions that match that search
        - So that i can click on a question and read the answers and comments on that question
  - As a logged in or logged out user, i would like to be able to view a specific question
    - When i'm on the `/question/:id` page
      - As a logged in user i would like to be able to post an answer to the question
        - Enter an answer into an answer form on the bottom of the page
      - As a logged in user i would like to be able to upvote/downvote the question, answers, and comments
        - Click on the upvote or downvote buttons that appear next to the questions, answers, and comments
      - As a logged in user i would like to be able to comment on the question
        - Enter a comment in to a comment form below the comment and hit a submit button
      - As a logged in user i would like to be able to comment on an answer to the question
        - Enter a comment in to a comment form below the comment and hit a submit button

### Delete Question
  - As a logged in user, i would like to be able to delete a question that i have asked
    - Submit a delete request to the `/question/:id` where the question was asked by the same user that is currently logged in

## Answers

### Create Answers
### View Answers
### Update Answers

### Delete Answer
  - As a logged in user, i would like to be able to delete an answer that i have submitted
    - Submit a delete request to the `/answer/:id` where the answer was asked by the same user that is currently logged in

## Comments
### Create Comments
### View Comments
### Update Comments
### Delete Comments
  - As a logged in user, i would like to be able to delete a comment that i have posted

## Tags
### Create Tags
### View Tags
### Update Tags
### Delete Tags

* refers to bonus features