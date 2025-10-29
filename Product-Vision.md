# **Product Vision**

**Overview**:
CultureQuest is an educational and competitive mobile game where players guess the country shown in Google Street View panoramas within a 1-minute timer. Players can unlock tiered hints based on factual country data (from an embedded mledoze/countries dataset) — ranging from geographical clues like area or landlocked status to easier clues such as region, borders, currencies, and capital initials. The player’s performance is tracked through an individual score history, encouraging self-improvement over time.

**Prototype**: https://www.figma.com/design/JwdXXM536tv3NMc9ouiwgb/CultureQuest?node-id=0-1&p=f&m=draw
<br/>

User stories: 
1. As a player, I want to see the remaining time so I know how much longer I have to answer.
2. As a player, I want to request hints during gameplay to make more informed guesses
3. As a player, I want to enter and submit my guess before time runs out.
4. As a player, I want to see my score throughout the game.
5. As a player, I want immediate feedback after submitting a guess so I know if it was correct.


Acceptance Criteria:
1. A visible countdown timer starts at 60 seconds and ends the game when it reaches 0.
2. The Hint button reveals clues related to the current country in order (Hard → Medium → Easy).
3. Players can type and submit guesses; answers are not case-insensitive.
4. The system displays the score at all times during the game. Score updates immediately after a guess or a hint. 
5. When time runs out or all questions are completed, the game displays the final score.


## *Core Features:*

### Game Structure

* Home Page: Entry point introducing the game and providing access to Start, About page, User Scores page. 

* Sign In / Log In: (planned) – Allows users to track their individual scores and progress over time.

* User Scores: Displays the player’s best score, played games (numerical), last played date.

* Game Page: The core experience — players explore real-world locations using Google Street View panoramas (powered by the Google Maps SDK for Android) to guess the country within a 1-minute round.

* About Page: Explains game rules, scoring, and credits data sources.


### Gameplay

- Each round begins at a random **Street View Panorama**, implemented using the **Google Maps SDK for Android**.
- The player has **60 seconds** to make as many correct guesses as possible.  
- **Tiered hints** are revealed progressively to assist guessing:  
  - **Hard:** Area, landlocked status  
  - **Medium:** Region, borders, currencies  
  - **Easy:** Subregion, capital initials  
- Hints are generated dynamically from the embedded **mledoze/countries** dataset (loaded from assets).  


### Scoring System

* Correct answer: +4 points

* Wrong answer: 0 points

* Using a 1 hint: +3 points

* Using a 2 hints: +2 points

* Using a 3 hints: +1 points


Final scores are compared against other players.


## Unique Value
**CultureQuest** is not just a guessing game — it blends geography and cultural learning into an interactive, time-based experience that encourages players to discover the world and improve their knowledge with every round.
