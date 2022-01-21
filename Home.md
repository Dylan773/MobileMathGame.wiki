The following images display screenshots taken from a game session within this application, there a more screens/activiites within this application but for simplicity, only the basic screens are being shown to illustrate a quiz session for the student.

This application also provides additional functionalities for admin accounts to add new questions and answers; with each entry saved to an SQLite database after valdiaton is approved. However, the purpose of this wiki is to illustrate the experience pupils will encounter throughout a game session.

### Main Menu
A simple activity, allowing the user to select their desired path.

![](https://github.com/Dylan773/MobileMathGame/blob/main/wiki/images/start%20screen.jpg)

### Question Activity
Screenshot taken from a displayed question within the GameQuiz activity, providing the user with a question and five possible answers. In-game validation prevents the user from accidentally or intentionally exploiting the game; the user cannot progress unless one of the five RadioButtons have been selected.

Upon start of each quiz session, 14 randomily chosen questions (2 per topic) are obtained via the SQLite database, with over 50 stored questions and 240+ possible answers.

![](https://github.com/Dylan773/MobileMathGame/blob/main/wiki/images/question.jpg)

### Quiz Result Activity
Upon quiz completion, the user is directed to this activity. The user's final score is displayed alongside an interactive pie chart using the AnyChart library, allowing them to view a more detailed result from their game session. Once the user has finished interacting with this activity, the button below redirects them to the application's main menu. However, during the transition process, the user's name, score and quiz date are saved and stored in the SQLite database for later view.

![](https://github.com/Dylan773/MobileMathGame/blob/main/wiki/images/result.jpg)