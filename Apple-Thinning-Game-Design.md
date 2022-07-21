## The message of this game

Sometimes farming seems cruel because it adjust the way plants grow in an artificial way for the sake of commercial success. Apple thinning might be one of them, but think in a different way. Apple thinning is an art. By sacrificing the mass of apples, we create elite apples through the hard work. We get to see beautifully grown apples in the end which was impossible without our care. How precious it is to collaborate with nature and grow delicious apples. And we can learn how to do it well by getting a high score in this game. 

## Core game loop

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

## Final game vision

The game is a time-limited apple thinning game to achieve higher scores. The score will be given based on how well, how many clusters, and how quickly (there is a timer to record combos) the player can thin apples. Each game play is 1 minute. 

**Menu**

In the game menu, you can see the following HUDs:

- Your current level
- Total coins you hold
- Your highest score and ranking (I can see what is my global ranking)
- Play button

There are two ranking chart, top ranking (number 1 to 10) and around your ranking (4 people ahead you and 5 people behind you). Each row of the ranking has the player's level, name, score. Bringing score logic means I need to implement login, player name registration. 

**Prepare for the game**

After hitting play button, users will be taken into the game preparation screen. In the preparation screen, I can see the following:

- Your total coins
- Togglable item options I can use in the game which consumes coins. (e.g., Coin +10%, Extra 10 seconds, Score +10%, Experience point +10%)
- Play button

**In the game**

In the game, the game has the following HUDs:

- Time remaining
- Current score
- Combo (the combo breaks when players did not pick any apple for 3 seconds)
- Pause button
- Pause dialog (prompting Resume or Exit to menu)
- Confirmation dialog (prompting Cancel or Confirm exit)
- Game flow obstacle (Obstacle that appears before and after the game play time)

In the game play scene, user is standing in a elevatable and stage. The apple trees will rotate automatically when the player finishes thinning all the clusters on a tree. The "finish thinning" is defined as "not more than 2 apple remaining on a cluster left". After the cluster is finished thinning, the cluster is not interactable anymore. The apple cannot be picked not dropped. 

Each apple tree has random apple clusters spawned in random position and numbers. The apple clusters have mixes of four types of apples.

- Healthy large apple (+200 points)
- Healthy small apple (+100 points)
- Damaged/diseased large apple (-300 points)
- Damaged/diseased small apple (-300 points)

The scores of the apples are applied when they are left on the cluster after the cluster is thinned. To get the higher score, the player need to thin the damaged/diseased apples first and leave the healthy and large apple or healthy and small apple if there aren't much large ones. 

The score, combo, and the remaining time are shown on the watches the player is wearing. In this way, player can focus on apple thinning. The game play should not be interrupted by the player turning heads to see a fixed scoreboard.

The apple tree is high, about the twice the height of the player. The player need to press a button UP/DOWN to elevate/lower the stage so that the player can reach the apples. (I am not sure if the platform should be moving automatically or let the player move) 

The score will accumulate each time a cluster has been finished thinning. The greater the combo becomes, the higher the score becomes for the cluster. The coin earning does not depend on combo but based on the experience of the player. There is a basic earning (like a minimum wage) plus extra pay that grows with level up. The more experienced apple farmer you are, the better you get paid. And the coin can be used to buy the items to be used in the game.

There is a pause button (could be an object near the player). The player can interact to pause the game. A HUD with "Resume" and "Back to Menu" options shows. Interacting with the "Back to Menu" shows a confirmation screen. 

**Game result screen**

After finishing the game, play a short video of the thinned apple grew into mature apples. 

Once the video finish, you see the following HUDs:

- Score (New record label if it was the highest score)
- Coin earned
- Experience point gained
- Play Again button (Takes the player back to game preparation screen)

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

*Last updated: July 21st 2022*