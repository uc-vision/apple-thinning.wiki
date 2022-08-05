
Task planning to achieve the final game design view: https://github.com/uc-vision/apple-thinning/wiki/Apple-Thinning-Game-Design

## Functionalities to be implemented

#### Core game loop

The long term game loop

1. Thinn apple
2. Score is given and get a reward (coin and experience)
3. Level up
4. Upgrade yourself (with a coin earned through the game play)
5. Thinn apple again

In the **Time Attack Mode** game play

1. An apple tree is given in front of the user
2. A player judge which apple to thin
3. A player thin apples
4. A player finishes thinning all the apple in a tree
5. The finished tree will be moved away and a new tree will be presented

In the **No Time Limit Mode**

1. An apple tree is given in front of the user
2. A player judge which apple to thin
3. A player thin apples and judge the apple thinning is done by themselves
4. An apple tree is evaluated and the feedbacks on how well it is thinned will be provided
5. Based on the feedback, the player plays again for better thinning

#### Core functionalities

**Level transitions**

- Menu --> On Time Attack mode selected, go to GamePreparation scene
- GamePreparation  --> Time Attack game play scene scene transition
- Game (time attack game) --> GameResults scene transition
- Menu --> On No Time Limit mode selecte, got to Game (no time limit game) scene

**Player data**

- Storing usernames in a database, establish HTTP connection for username, highest score, current ranking, level, coins

**Time attack game play**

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

**No time limit mode**

- Togglable visibility instructions board for player to read as a cheat sheet during the game. Hide and show using a button.
- Play exit to menu during game. Letting player confirm exiting the game. 
- Elevatable platform for players to go up and down.
- Player finish playing by hitting "Finish" button. 
- Entering "Evaluation" mode when hitting the "Finish" button. (but still in the same scene). Simply the apples become none interactable but has a visual feedback and score on each cluster so that the player can review how well she thinned each cluster. 
- Score calculating logic on the game finish. Track the individual cluster scores and the total score of the tree. The evaluation metrics are documented in [[Apple thinning evaluation criteria and metrics](https://github.com/uc-vision/apple-thinning/wiki/Apple-thinning-evaluation-criteria-and-metrics)](https://github.com/uc-vision/apple-thinning/wiki/Apple-thinning-evaluation-criteria-and-metrics)
- For each cluster, count the number of apples left on the cluster. If two apples left, give add 300 points, if it was 2±1 apples left, add 50 points. Otherwise the cluster will be marked as zero points and no further calculation is needed. 
- Points will be added depending on the type of apples. +100 points on healthy small apples, +200 points on healthy large apple, and +0 points on damaged/diseased apple. 
- An apple left on the top part of the cluster (more sun exposure) will have +50 points. An apple growing on the lower part of the cluster will have +0 points.
- The above points are calculated as points of a cluster. The cluster points are added and have a total score. Since the number of apples are randomized each time, the average score of a cluster will also show as a consistent measurement. 
- Visual feedback represented on the apple cluster. An under thinned cluster will have a red exclamation icon on it. 
- A cluster with a damaged/diseased apple shows a yellow exclamation icon. 
- If the cluster is neither over thinned, under thinned, and has no damaged apples, there will be starts icon on it. 200~300: one star, 301~400: two stars, 401~500: three stars.
- Touching the icon reveals a board of text with further explanation. For example, if the cluster was under thinned, there will be a message saying "There should be only two apples left on a cluster". If the apples are healthy but not having a good sun exposure, the message would be "You thinned down to the right number of apples. All apples are healthy. Try leave apples on the upper part of the cluster that gets more sunshine. "
- Touching the board can hide it again. The board can be kept visible and open another cluster's text board. 
- There is a game results board in the evaluation mode. The game results shows the total score, the number of clusters interacted by the player, the number of clusters not interacted (perhaps the player couldn't find it), and the average score of each cluster, and the grade depending on the average score. 
- The range of the average score of a cluster is 0 to 500. The grade scale is, 0~100: D, 100~200: C, 200~300: B, 300~400: A, 400~500: S. 
- Player press "Finish reviewing" button to exit the evaluation mode. A dialog with two buttons "Play again" and "Exit to menu" pop ups.  Play again restarts the no time limit mode game, exist to menu takes the player to Menu scene. 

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
- In No Time Limit game mode, an instruction board, finish thinning button, feedback icons (red/yellow exclamation, one/two/three stars), overall game results board, finish reviewing button, play again or back to menu dialog.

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

- "New Score" label on the total score if it was the highest score. 
- Build `Menu` including Player's highest score, coins. Not ranking
- Transition from `Menu` to `GamePlayScene`, `GamePlayScene` to `Menu` (when play exit the game), `GameResultsScene` to `Menu`. 

#### 4th Sprint: 8th August ~ 17th August

- Set up a database to store the score of the player. 
- Completing the Player data field (player's name, highest score, holding coins, experience point, level)
- Score calculation logic in `GamePlayScene_NoTimeLimit`.  <-- setting No Time Limit mode higher priority than time attack mode. 
- Building scenes for visual feedbacks (icons and text board) in the No Time Limit mode. Build game flow control objects such as Quit and exit to menu button, Finish thinning button, Finish reviewing button, play again or back to menu dialog. 
- Build `GamePreparation` scene including current coins, items option, Start Game button.
- Transition between `Menu` to `GamePreparation` and `GamePreparation` to `GamePlayScene`. 

#### 5th Sprint: 18th August ~ 27th August

- Persisting the highest cluster average point of No Time Limit mode under the user in a database. 
- Load the highest cluster average point of No Time Limit mode on Menu scene to show as the player status. 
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

*Last updated August 5th 2022*