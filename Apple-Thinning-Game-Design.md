## The message of this game

Sometimes farming seems cruel because it adjust the way plants grow in an artificial way for the sake of commercial success. Apple thinning might be one of them, but think in a different way. Apple thinning is an art. By sacrificing the mass of apples, we create elite apples through the hard work. We get to see beautifully grown apples in the end which was impossible without our care. How precious it is to collaborate with nature and grow delicious apples. And we can learn how to do it well by getting a high score in this game.

## Core game loop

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

## Final game vision

There are two game modes, one is time attack, one is no time limit. Two game modes provides different purposes. Time attack mode is for focused on gamification for entertaining players with frenetic feelings. No time limit mode focuses on training aspects. It provides detail feedbacks on the apple thinning process and emphasizes accuracy than speed.  

#### Menu

Menu level is for the player to check her status and to choose a game mode to play.

In the game menu, you can see the following objects:

- Your current level (the player's experience)
- Total coins you hold
- Your highest score and ranking (I can see what is my global ranking) of time attack game modes
- Choose game mode dialog with "Time Attack" button and "No Time Limit" button

There are two ranking chart, top ranking (number 1 to 10) and around your ranking (4 people ahead you and 5 people behind you). Each row of the ranking has the player's level, name, score. Bringing score logic means I need to implement login, player name registration.

#### Prepare for the Time Attack game

After hitting "Time Attack" button in Menu scene, users will be taken into the game preparation screen. In the preparation screen, I can see the following:

- Your total coins
- Togglable item options I can use in the game which consumes coins. (e.g., Coin +10%, Extra 10 seconds, Score +10%, Experience point +10%)
- Play button

#### In Time Attack game

The game is a time-limited apple thinning game to achieve higher scores. The score will be given based on how well, how many clusters, and how quickly (there is a timer to record combos) the player can thin apples. Each game play is 1 minute.

In the game, the game has the following objects:

- Remaining time display watch (on the player's left wrist)
- Current score and current combo display watch (on the player's right wrist)
- Pause button
- Pause dialog (prompting Resume or Exit to menu)
- Confirmation dialog (prompting Cancel or Confirm exit)
- Elevatable platform for player to stand with elevate/lower button
- Game flow control obstacle (to show the game start and end)

In the game play scene, user is standing in a elevatable stage. The apple trees will rotate automatically when the player finishes thinning all the clusters on a tree. The "finish thinning" is defined as "not more than 2 apple remaining on a cluster left". After the cluster is finished thinning, the cluster is not interactable anymore. The apple cannot be picked nor dropped.

Each apple tree has random apple clusters spawned in random position and numbers. The apple clusters have mixes of four types of apples.

- Healthy large apple (+200 points)
- Healthy small apple (+100 points)
- Damaged/diseased large apple (-300 points)
- Damaged/diseased small apple (-300 points)

The scores of the apples are applied when they are left on the cluster after the cluster is thinned. To get the higher score, the player need to thin the damaged/diseased apples first and leave the healthy and large apple or healthy and small apple if there aren't much large ones.

The apple tree is high, about the twice the height of the player. The player need to press a button UP/DOWN to elevate/lower the platform so that the player can reach the apples. (I am not sure if the platform should be moving automatically or let the player move)

The score will accumulate each time a cluster has been finished thinning. The greater the combo becomes, the higher the score becomes for the cluster. The combo breaks when players did not pick any apple for 3 seconds. The coin earning does not depend on combo but based on the experience of the player. There is a basic earning (like a minimum wage) plus extra pay that grows with level up. The more experienced apple farmer you are, the better you get paid. And the coin can be used to buy the items to be used in the game.

There is a pause button (could be an object near the player). The player can interact to pause the game. A dialog with "Resume" and "Back to Menu" options shows. Interacting with the "Back to Menu" shows a confirmation dialog. Hitting "Cancel" on the confirmation dialog brings the previous dialog, while hitting "Exit" on the confirmation takes the player back to the Menu scene.

#### Time Attack game result screen

Game results scene has the following objects:

- Game results board that shows
  - Score (New record label if it was the highest score),
  - Coin earned
  - Number of apples picked
  - Max combo
  - Experience point gained

- Dialog with buttons
  - Play Again button (Takes player to the time attack mode game preparation scene)
  - Back to Menu button (Takes the player back to the Menu scene)


#### In No Time Limit game

Objects in this scene are:

- Instructions board as apple thinning rules cheatsheet
- A button ot hide and show the instructions board
- Exit to menu button
- Confirmation dialog (prompting Cancel or Confirm exit)
- Elevatable platform for player to stand with elevate/lower button
- Finish apple thinning button (pressing this will take player to evaluation mode)

In this game mode, there is no time limit and the game flow is controlled by the player. This game mode is for testing if the player understands all the rules of apple thinning and practice it. The player needs to apply the following rules.

1. Thin down each cluster to two apples.
2. Remove diseased apples and leave healthy apples.
3. Remove smaller apples and leave larger apples.
4. Leave apples with more sun exposure.

There is an apple tree standing in front of the player. Same as the Time Attack mode, there is a elevatable platform for the player to stand. The player press elevate and lower button to control the platform height.

Player can read instructions board or test there memory without reading the instructions. The player thin the apples following the rules. Once the player thinks the thinning is completed, she presses "Finish" button to go to evaluation mode. In this mode, each cluster on the tree will be labeled to show feedback to the player.

#### No Time Limit game evaluation mode

This is not an independent scene but will take place in the no time limit game mode scene.

See [Apple thinning evaluation criteria and metrics](https://github.com/uc-vision/apple-thinning/wiki/Apple-thinning-evaluation-criteria-and-metrics) for No Time Limit mode score calculation.

If followed the rule, it will show positive visual effect. If failed to follow the rule, there will be a negative visual effect. Numeric points will also show for each cluster so as the total score of the tree. Interacting with the cluster, it will explains which rules were met or not as a text on the board. Interacting again will close the board. A board can be left open and other board can be opened.

On each cluster, there are points visible without opening the board. The total score and grade will show on a score board. Once the player finished reviewing the feedback, player can press "Finish reviewing" button. It will prompt a dialog asking "Play again" or "Back to menu". Pressing play again restarts the No Time Limit game mode. Pressing back to menu will take the player to go to Menu scene withou any confirmation dialog.

## MDA framework

Learning resources:

- Explaining the MDA Design Framework | Video Game Design: https://www.youtube.com/watch?v=NxiGduvDJ8s&t=564s&ab_channel=TheLastBacon
- Applying the MDA Framework for Video Game Design to Productivity: https://medium.com/swlh/applying-the-mda-framework-for-video-game-design-to-productivity-8329115ce30f
- MDA: A Formal Approach to Game Design and Game Research: https://users.cs.northwestern.edu/~hunicke/MDA.pdf

#### Apple thinning game

Based on the game design of the apple thinning stated in https://github.com/uc-vision/apple-thinning/wiki/Work-log-31-(29-06-2022), this game can be fit into MDA framework as following.

| Mechanics                                                    | Dynamics                                                     | Aesthetics                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| A healthy apple gains points, a damaged apple gives a penalty. | The player will pick the damaged apples at the first priority. | Feeling anxious about getting penalised.                     |
| Larger apple gives more points than smaller apple. But sometimes need to leave the small one if there is not enough large one. | The player tries to pick the small apples and leave large ones. | Accomplishment feeling when thinned the right one. Regret when thinned the large one that could have gave you higher score. |
| The player stands on a elevatable stage.                     | The player does not need to locomote in the game. Instead, the player needs to elevate/lower the stage. | More immersion, as locomotion may break the immersion. Frustration when player needs to wait until the stage gets to the position where the player can reach apples. |
| One game play is 1 minute.                                   | The player will thin the apple as fast and efficient as she can. | Stressed under the time constraints.                         |
| The player can level up by gaining experience point through the game play. The more you gain the experience, the more you get payed in each game play. | The player engages on playing to earn money, buy items, and play the game for the higher score. | Excited to try a new game with the effect of items.          |
| Other player can see your level if on the global ranking chart. | The player compares the correlation between the score and the level. | Feels dominating when having a higher score than upper level player. Feels dominated when having a lower score than lower level player. |
| There are items that gives you extra time, experience, coin, and score. | The player plans the combination of the items. When she aims to do the serious play to get her highest score, she will use all the items. If this is a practice, she might use less or none items. | Expression. The player will build his own strategy to practice or challenge his best score. |

*Last updated: August 4th 2022*
