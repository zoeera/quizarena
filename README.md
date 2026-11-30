# quizarena
A real-time multiplayer quiz platform where a host runs timed quizzes and players compete on a live leaderboard.
## Requirements

### Functional
- The host can register with name, email, and password.
- The host can log in with email and password.
- A player can join a game using a room code and a nickname, with no account.
- The host can set the time limit per question.
- The host can create a quiz with a title and multiple-choice questions.
- The host can start a game and get a room code.
- The host can see players appear as they join.
- A player can submit one answer per question.
- The points are calculated based on quickness (bonus) and correctness.
- The players can view the live leaderboard after each question ends.
- After the quiz ends the final leaderboard podium appears.
- The host can view the results of past games.
- The host can edit or delete their own quizzes.
- If a player answers wrong then they score 0.
- The host can start the quiz once players have joined.
- The host can move to the next question after each result.
- Answers submitted after the timer ends are not accepted.
- The question and answer options disappear from the player's screen when the timer ends.

### Non-Functional
- Passwords are stored hashed, never as plain text.
- The leaderboard updates within 2 seconds.
- Each room supports at least 20 concurrent players.
- A player who disconnects can rejoin within 60 seconds and keep their score.
- Answer timing is measured by the server, not the player's device.
- The server rejects any attempt to delete or edit a quiz that the logged-in host does not own.
- The correct answer is not sent to players until the question's timer ends.

## Schemas
### User (host)
- name: string
- email: string, unique
- passwordHash: string
- createdAt: date

### Quiz
- title: string
- ownerId: string 
- createdAt: date
- questions: list of questions

### Question
- text: string
- options: list of strings
- correctOption: string
- timeLimitSeconds: number
Note: correctOption is never sent to players until the timer end

### GameSession
- roomCode: string
- quizId: string
- hostId: string
- status: string (waiting, inProgress, finished)
- mode: string ("classic")
- currentQuestionIndex: number
- players: list of players

### Player (inside GameSession.players)
- nickname: string
- score: number
- isConnected: boolean
- answers: list of answers

### Answer (inside Player.answers)
- questionIndex: number
- chosenOption: string
- timeTakenMs: number
- pointsEarned: number

### Design decisions
- Players are stored inside GameSession because they have no accounts and only exist for the length of one game.
- The server rejects a second answer because it checks the player's answers list for an existing entry with the same questionIndex before saving a new one.

## API Endpoints

### Auth
- POST /auth/register: create a host account
- POST /auth/login: log in a host

### Quizzes
- POST /quizzes: create a quiz
- GET /quizzes: get the list of the logged-in host's quizzes
- PUT /quizzes/:id: edit a quiz
- DELETE /quizzes/:id: delete a quiz

### Games
- POST /games: create a game session from a quiz and get a room code
- GET /games/:id/results: get the results of one finished game
