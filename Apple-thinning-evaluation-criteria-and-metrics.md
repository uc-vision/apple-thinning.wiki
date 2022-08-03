## Apple thinning rules

In the game, there are four types of apples growing in a tree:

- Healthy large apple
- Healthy small apple
- Damaged/diseased large apple
- Damaged/diseased small apple

The player needs to thin apples by following these rules:

1. Thin down each cluster into two apples
2. Remove damaged/diseased apples and leave healthy apples
3. Remove smaller apples and leave larger apples
4. Leave apples with more sun exposure

These rules are ordered in priority. The top rules are the most important and not following the impacts of the rule the outcome the most.

The game is designed so that the player needs to judge if these rules are applied in thinning process by herself. The feedback on whether or not a cluster is thinned properly will not be given until the end of the game. To end the game, the player needs to make sure all the clusters are thinned and press the "Finish" button to go to the evaluation scene.

## Score Metrics

The game has a scoring system to represent how well the thinning was. The score calculation is done once at the end of the game. It will be no score calculation during the game. The score is calculated as followed:

Rule 1: Thin down each cluster into two apples

- Two apples are left on a cluster -> +300 points
- One or three (one apple error) are left on a cluster -> +50 points
- Zero or more than four are left on cluster -> the cluster is marked 0 points and no further calculation

Rule 2: Remove damaged/diseased apples and leave healthy apples

- A damaged/diseased apple in a cluster -> +0 points

Rule 3: Remove smaller apples and leave larger apples

- Healthy small apple -> +100 points
- Healthy large apple -> +200 points

Rule 4: Leave apples with more sun exposure

- Leaving an apple growing on the upper part of the cluster -> +50 points
- Leaving an apple growing on the lower part of the cluster -> +0 points

## Points to clarify with apple farmers

1. The four apple thinning rules are ordered in the priority and meeting the higher priority brings larger incentives. Are they the right priority? And are the incentives in the right scale?
2. About Rule 1, does the number of apples should be left on the cluster right? Is there are more complicated rules for the final cluster size?
3. If the number of apples to leave on cluster changes, is it important for the training system to handle the functionality to configure the number? If so, how important is this rule among others?
4. For Rule 2, how heavy should I penalize when leaving a damaged apple?
5. For Rule 3, a large apple gives twice the points of small apples. Is this scale appropriate?
6. I did not create a rule of distances between clusters, such as having clusters apart for about 15 cm or more. How important is the rule among the other rules. 
7. Is there any other rules that but important and missing from the list?
8. Please leave any comments if you have any.
