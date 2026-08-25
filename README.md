# The-App

## MVP app spec

### Product goal
Build a simple learning app that helps users:

1. Check whether a password is weak, okay, or strong
2. Practice spotting phishing emails with a short quiz

This MVP should stay small, easy to explain, and easy to build in any stack.

### Target user
- A beginner who wants quick feedback on password safety
- A learner who wants basic phishing awareness practice

### MVP scope

#### Feature 1: Password strength checker
- User enters a password into a form
- App gives instant feedback
- App explains why the password is weak or strong
- App suggests ways to improve it

#### Feature 2: Phishing email quiz
- User sees one email example at a time
- User chooses whether the email is safe or phishing
- App immediately says whether the answer is correct
- App explains the warning signs in simple language
- App shows the final score at the end of the quiz

### User stories

#### Password strength checker
- As a user, I want to type in a password and instantly see its strength so I know whether it is safe to use.
- As a user, I want clear reasons for the score so I understand what makes a password weak or strong.
- As a user, I want simple improvement tips so I can create a better password.

#### Phishing email quiz
- As a user, I want to review sample emails one by one so I can focus on a single decision at a time.
- As a user, I want to guess whether an email is phishing or safe so I can practice a real-world security skill.
- As a user, I want instant feedback after each answer so I can learn from mistakes right away.
- As a user, I want a final score so I can track how well I did.

### Basic flows

#### Flow 1: Password strength checker
1. User opens the app home page
2. User selects the password checker feature
3. User types a password
4. App evaluates basic rules such as length, uppercase letters, lowercase letters, numbers, and symbols
5. App shows:
   - a strength label such as Weak, Medium, or Strong
   - short feedback on why
   - suggestions for improvement
6. User edits the password and sees updated feedback

#### Flow 2: Phishing email quiz
1. User opens the app home page
2. User selects the phishing quiz feature
3. App shows a sample email
4. User chooses Safe or Phishing
5. App shows whether the answer is correct
6. App explains the signs, such as suspicious links, urgent language, spelling mistakes, or unexpected requests
7. User moves to the next question
8. After the last question, app shows score and a short summary

### Suggested MVP screens
- Home page
- Password checker page
- Phishing quiz page
- Quiz results page

### Basic data/content needed
- A simple password scoring ruleset
- 5 to 10 sample phishing/safe emails for the quiz
- Explanations for each quiz answer

### Nice-to-have ideas for later
- Password generator
- Progress history for quiz scores
- Timed quiz mode
- More phishing examples by difficulty
- Short security tips page

### Out of scope for MVP
- User accounts
- Saving passwords
- Real email inbox scanning
- Advanced analytics
- Multiplayer or social features

### Beginner-friendly build order
1. Create a home page with two buttons: Password Checker and Phishing Quiz
2. Build the password checker with hard-coded rules
3. Build the quiz using hard-coded sample emails
4. Add score tracking and results page
5. Polish the wording and layout