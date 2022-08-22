**Fruitlet thinning rules**

In the game, there are four types of fruitlets growing in a tree:

- Healthy large fruitlet
- Healthy small fruitlet
- Damaged/diseased large fruitlet
- Damaged/diseased small fruitlet

The player needs to thin fruitlets by following these rules:

Rule 1. Thin down each cluster into two fruitlets

Rule 2. Remove damaged/diseased fruitlets and leave healthy fruitlets

Rule 3. Remove smaller fruitlets and leave larger fruitlets

Rule 4. Leave fruitlets with more sun exposure

These rules are ordered in priority. The top rules are the most important and not following the impacts of the rule the outcome the most.

The game is designed so that the player needs to judge if these rules are applied in thinning process by herself. There will be some positive/negative feedbacks on how well the thinning is done during the game. For example, when thinned a diseased fruitlet, there will be positive feedback. Thinning the healthy and large fruitlet while leaving diseased or small fruitlet gives negative feedbacks. 

Even though there are feedbacks to support the thinning, the player has to find all the fruitlets on the tree without obvious hints. The full feedback on whether or not clusters are thinned properly will not be given until the end of the game. 

To end the game, the player needs to make sure all the clusters are thinned and press the "Finish" button to go to the evaluation scene.

**Evaluation scheme**

The thinned tree will be evaluated based on the four rules and following stats are provided. 

Rule 1: Thin down each cluster into two fruitlets

- Number of clusters thinned to the right number (two)
- Number of clusters over-thinned
- Number of clusters under thinned
- Number of clusters missed (untouched)

Rule 2: Remove damaged/diseased fruitlets and leave healthy fruitlets

- Number of damaged fruitlets left

Rule 3: Remove smaller fruitlets and leave larger fruitlets

- Number of large fruitlets left
- Number of small fruitlets left

Rule 4: Leave fruitlets with more sun exposure

- The number of fruitlets left under strong sun exposure

**Visual representation of the feedbacks**

There will be positive and negative visual effect based on whether or not following the rules. Each cluster will have a collapsible GUI board for the feedback. It will brief explain which rules passed and which rules failed. 

Rule 1: Thin down each cluster into two fruitlets

- Cluster that is thinned down to the right number (two) --> If Rule 2 also passes, show a green tick mark ✔️ above it.
- Cluster that is overthinned, under-thinned, or missed --> Show a red exclamation mark ❗ above it. 

Rule 2: Number of damaged fruitlets left

- Cluster with damaged fruitlet left --> Have flies buzzing around the diseased apple and show a yellow exclamation icon ⚠️ above it.
- Cluster without any damaged fruitlet left --> If Rule 1 also passes, show a green tick mark ✔️ above it. 

Rule 3: Remove smaller fruitlets and leave larger fruitlets

The visual feedbacks on the Rule 3 is only available once the cluster passes both Rule 1 and Rule 2. This means there will be exactly two healthy apples on the cluster that shows the following feedback.

- Two large fruitlets left --> If also has a fruitlet or two passing Rule 4, show three stars ⭐⭐⭐ below the cluster, otherwise two stars ⭐⭐
- One large fruitlet and one small fruitlet --> If also has a fruitlet or two passing Rule 4, show two stars ⭐⭐ below the cluster, otherwise one star ⭐
- Two small fruitlets left --> If also has a fruitlet or two passing Rule 4, show three stars ⭐ below the cluster, otherwise no star

Rule 4: Leave fruitlets with more sun exposure

- Fruitlet in the top part of cluster left --> Shining effect on the fruitlet and contribute +1 star ⭐ (see the previous rule)

**Points I would like to have clarification**

The rules and the evaluation schemes are designed based on the knowledge I learned from my friend who has fruitlet thinning experience, online articles, and YouTube videos. I would be grateful if you could give me feedback on this and help me refine the design by answering the following questions. Either replying to this email or answering in the meeting would be great.

1. The four fruitlet thinning rules are ordered in the priority. Are they the right priority? This question helps me resolve some of the colliding conditions.
2. About Rule 1, does the number of fruitlets should be left on the cluster right? Is there are more complicated rules for the final cluster size?
3. If the number of fruitlets to leave on cluster changes, is it important for the training system to handle the functionality to configure the number? If so, how important is this rule among others?
4. For Rule 2, in the case of a cluster having only one or two fruitlet left from the beginning, should a damaged/diseased fruit thinned or left to follow the Rule 1? 
5. For Rule 3, is having a stats of the number of small/large apples left on the tree valuable?
6. I did not create a rule of distances between clusters, such as having clusters apart for about 15 cm or more. How important is the rule among the other rules?
7. Is there any other rules that are important but missing from the list?
8. Please leave any comments if you have any.