# **Product Vision**

**Overview**:
CultureQuest is an educational and competitive mobile game that combines the immersive experience of Google Street View with cultural learning. Players explore real-world locations, use hints to learn about different countries, and compete on a global leaderboard.

**Prototype**: https://www.figma.com/design/JwdXXM536tv3NMc9ouiwgb/CultureQuest?node-id=0-1&p=f&m=draw
<br/>
Prototype flow: 


User stories: 
1. As a user I want to get a hint so that I can make a better guess
2. As a user I want to be able to type in my guess so that I can play the game.
3. As a user I want to see my score so that I would know how I have performed
4. As a user I want to see how many lives I have left, to know how many guesses I can make. 
5. As a user I want to see the result of my guess so that I would know whether or not I guessed correctly. 


Acceptance Criteria:
1. User clicks the hint button and the system provides a relevant hint for the current country.
2. User types in the input field and submits it.
3. The current score is always displayed in the top left corner of the screen
4. The number of remaining lives are displayed in the top left corner of the screen
5. The system provides feedback on whether the users guess was correct or not.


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

* Correct answer: +3 points

* Wrong answer: –5 points

* Using a hint: +1 points

Final scores are compared against other players


## Unique Value
CultureQuest is not just a guessing game — it blends geography, culture, and competition into an interactive learning experience, encouraging players to discover the world while having fun.