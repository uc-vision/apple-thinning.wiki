Task planning to achieve the final game design view: https://github.com/uc-vision/apple-thinning/wiki/Apple-Thinning-Game-Design

## Functionalities to be implemented

#### Core game loop

The long term game loop

1. Thinn apple
2. Score is given and get a reward (coin and experience)
3. Level up
4. Upgrade yourself (with a coin earned through the game play)
5. Thinn apple again

In the game play

1. An apple tree is given in front of the user
2. A player judge which apple to thin
3. A player thin apples
4. A player finishes thinning all the apple in a tree
5. The finished tree will be moved away and a new tree will be presented

#### Core functionalities

- Menu --> GamePreparation scene transition
- GamePreparation  --> Game scene transition
- Game --> GameResults scene transition
- Storing usernames in a database, establish HTTP connection for username, highest score, current ranking, level, coins.
- Purchasing items in the game preparation scene with coins
- Use purchased items in the game play. The costs of items are, Coins +10%: 100 coin, Experience point boost: 100 coin, Score +10%: 200 coin, Extra 10 seconds: 300 coin.
- Persist the item selected so that next time player can use the same item without selecting them again.
- Give the player 5 seconds for get set ready countdown.
- 60 seconds game play timer. It should be 70 seconds if the player select +10 seconds item. 
- Player can pick apples during the game play. 
- The score is tracked and updated on the score board. 
- If player can keep picking apple with less than 3 seconds interval, Combo will accumulate. 
- For each combo, there will be +combo% on the score. E.g., At 14 combo, picking the healthy large apple (2pt) worth 2.28 pt. At 20 combo, there will be 2.4pt. 
- If the player selects the +10% item, the final score will be +10% after the game. 
- Coin is rewarded in each game play. There is always 100 coins rewarded as the base. On to of that, player's level x 10 coins are rewarded. In the end, if the player have selected the Coin boost item, the total coin will be +10% in the end. E.g, for Level 12 player who bought Coin boost. ((100 coins) + (120 coins)) x 1.1 = 242 coins. 
- Player can pause the game and exit to the menu or resume. If exit, the player will loose the coins used to buy items. The score will be zero and no experience gained. 
- If the player press the resume button, the game will resume immediately.
- Player can elevate and lower the platform she is standing by interacting with the elevate button and lower button. This is for reaching apples in the low and high position. 
- There is only one tree presented in front of the player. The player needs to thin all the cluster on the tree to go to the next tree. 
- Definition of finished thinning is "each cluster has not more than 2 apples remaining". 
- Based on the size and condition of apples in the cluster, the score is defined. Healthy large apple: 200 points, healthy small apple: 100 point, Damaged large/small apples: -300 point (penalty). 
- A finished thinning tree is replace with a new apple tree and presented in front of the player. 
- After the game as finished, the player is taken into the Game Result Scene.  
- In the Game Result Scene, you can see the total score, coins, experience point earned.
- The player can play again or go back to the menu. Which means there will be GameResults --> Menu and GameResults --> GamePreperation transition. 

#### Scene building

- Login or registration in the game.
- Player's highest score board
- Rankings around the player's score range (4 player ahead and 5 behind) board
- Top rankings (top 10) board
- Player's level board
- Player's coins board
- Play button
- Current coin amount that subtracted when selecting items
- Items selection GUI
- Randomized apple spawning tree
- Elevatable platform for users stand on including elevate button and lower button attached
- Pause button during the game
- Popup with Resume button and Back to Menu button.
- Game play GUI (score, remaining time, combo)
- Game results GUI (total score, coins, experience point)
- A New Score label on the total score if it is the player's highest score ever. 

#### Software engineering chores

- Extending scene/script when creating a level.
- Code comments on the document. 

## Distributing Features to Sprints

Following Rutger's milestone, the implementation of the game should finish at 12th of September. I am going to follow Agile methodology for this project management and implement features in the following sprints. 

#### 1st Sprint: 9th July ~ 18th July

- Build `GamePlayScene` including sky, ground, apple tree, elevatable platform, elevate/lower buttons, pause button, resume or exit popup, GUI board for score, remaining time, and combo. 
- The combo tracking and score calculation based on current combo. 
- Elevating/lowering platforms by interacting with the buttons.
- Pausing functionality and the resume or exit popup. Exit button does not have functionality yet as there is no Menu scene.
- The GUI board rendering the scores and combo real-time. Need to be aesthetic to some extent. 

#### 2nd Sprint: 19th July ~ 28th July

- Build `GameResultsScene` including a GUI to show the total score, coins, experience point. Also, "Play Again" button and "Back to Menu" button with a temporal destination. 
- Transition from the `GamePleyScene` to `GameResultsScene` and the other way round. 
- A video of thinned apples growing mature. 

#### 3rd Sprint: 29th July ~ 7th August

- Set up a database to store the score of the player. 
- "New Score" label on the total score if it was the highest score. 
- Build `Menu` including Player's highest score, coins. Not ranking
- Transition from `Menu` to `GamePlayScene`, `GamePlayScene` to `Menu` (when play exit the game), `GameResultsScene` to `Menu`. 

#### 4th Sprint: 8th August ~ 17th August

- Completing the Player data field (player's name, highest score, holding coins, experience point, level)
- Build `GamePreparation` scene including current coins, items option, Start Game button.
- Transition between `Menu` to `GamePreparation` and `GamePreparation` to `GamePlayScene`. 

#### 5th Sprint: 18th August ~ 27th August

- Passing the items options to from `GamePreparation` to `GamePlayScene`. 
- Persisting the items options under the user. 
- Update the `GamePlayScene` so that effects of the item use is reflected. E.g., score +10%, Extra 10 second, +10% coin, more experience. 

#### 6th Sprint: 28th August ~ 6th September

- User login and registration process. 
- Saving the game data under the player in the database. 
- Getting and showing player's rankings.
- Update all the scenes if using a hard coded data and replace with the player data. 

#### 7th Sprint: 7th September ~ 12th September

- Test play a lot and fix any bugs due to the integrations.
- Polishing the GUI aesthesis.
- Make the app available online (?).

*Last updated July 12th 2022*