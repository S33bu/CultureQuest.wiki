# **Product Vision**

**Overview**:
CultureQuest is an educational and competitive mobile game that combines the immersive experience of Google Street View with cultural learning. Players explore real-world locations, use hints to learn about different countries, and compete on a global leaderboard.

**Prototype**: https://www.figma.com/design/JwdXXM536tv3NMc9ouiwgb/CultureQuest?node-id=0-1&p=f&m=draw
<br/>

User stories: 
1. As a user I want to see remaining lives so that I know many attempts I still have. 
2. As a user I want to request a hint so that I can make a more informed guess.
3. As a user I want to be able to type in my guess so that I can play the game.
4. As a user I want to see my score so that I can track my performance across guesses. 
5. As a user I want to get immediate feedback on my guess so that I know whether I was correct and what happens next. 


Acceptance Criteria:
1. The system always shows the remaining lives during gameplay
2. User clicks the hint button and the hint that is shown is tied to the current country. 
3. The user can enter and submit a guess, the guess is compared against the correct answer case-insesitively. 
4. The system displays the score at all times during the game. Score updates immediately after a guess or a hint. 
5. After each submit guess, if incorrect the user sees "correct" and the round ends. If incorrect, the user sees "incorrect", their remaining lives decrement, and game contiones if lives > 0. 


## *Core Features:*

### Game Structure

* Homepage: entry point, introduction to the game.

* Sign In / Log In: user authentication to track scores.

* Users & Leaderboard: shows player rankings and stats.

* Game Page: the core experience, powered by Google Street View.


### Gameplay

* Players begin each round in a Street View location retrieved via Google Maps API.

* Each game session consists of a set of rounds

* Players have a limited number of lives and hints per session.

* Hints appear as pop-up notes and are generated from open-source datasets (e.g. [mledoze/countries](https://github.com/mledoze/countries)
, [awesome-world](https://github.com/planetopendata/awesome-world)
), providing facts about the country.

### Scoring System

* Correct answer: +4 points

* Wrong answer: 0 points

* Using a 1 hint: +3 points

* Using a 2 hints: +2 points

* Using a 3 hints: +1 points


Final scores are compared against other players.


## Unique Value
CultureQuest is not just a guessing game — it blends geography, culture, and competition into an interactive learning experience, encouraging players to discover the world while having fun.