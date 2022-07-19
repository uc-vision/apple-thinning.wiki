## Goal of this spike

To show the apple thinned by the player (or a general apple tree model) growing into red, large, mature apples, a cinematic scene should be inserted. The goals of this spike are:

- Explore possible approaches on cinematic scene in VR and make a decision on one approach
- Find out how to implement it in Godot, state any plugin if needed

## Cutscene in VR

There are ways of inserting cutscenes in VR

#### Theater mode (2D)

Screen in a void that shows a story. If the transition between the game play mode and cutscene is done poor, it will break immersion. It can clearly show players that the cutscene is started and it is not interactable. In Reddit discussion, there was an opinion that in VR, this type of cutscene should not exist because it will break immersion.

#### Frozen in Place

You can't locomote in the game scene while the cutscene is happening. It may cause motion sickness if the player is not be able to move in the game scene even if she move in the real world. 

#### Locked in Room

Player can move around but in a confined space. This will not cause motion sickness and does not break immersion. But it cannot force player to observe what we want to present in the cutscene. 

Resources:

- https://www.reddit.com/r/virtualreality/comments/qc11cx/how_should_vr_handle_cutscenes/
- 14 Minutes of "Hellblade: Senua's Sacrifice" VR Gameplay: https://www.youtube.com/watch?v=_sanPP6-pnY&ab_channel=RoadtoVR
- Hellblade VR Cutscene Transitions: https://www.reddit.com/r/unrealengine/comments/jem5q7/hellblade_vr_cutscene_transitions/
- Lone Echo - The Complete Cinematic Walkthrough at 60fps: https://www.youtube.com/watch?v=zxPuZYMIzuQ&ab_channel=ShakenMartini

## Cutscene in Godot

To move nodes in a time sequence, Godot provides AnimationPlayer. There are plenty of tutorial about AnimationPlayer in Godot on YouTube. 

Resources: 

- Godot Basic Cutscene Tutorial: https://www.youtube.com/watch?v=S1s7_6NrsGI&ab_channel=Calame321
- AnimationPlayer Godot docs: https://docs.godotengine.org/en/stable/classes/class_animationplayer.html

## Decisions 

I  decided to make the Looked In Room way of presenting cutscene. The player can move in the game result scene but showing apple trees growing mature around the player. Setting up the scene to surround a player with apple trees can make user stay in that position and also does not need to have one focus point in the scene. The player can see any apple around her growing into red apples. 

The cutscene will be implemented using Godot `AnimationPlayer`. Apple trees that has only two apples per cluster can be the initial state. As the frame elapse, the apple scale and mesh color can be changed programmatically. Research on Godot API to set apple scale and mesh color should be done in the actual implementation task.

_Spike done by Haruka Ichinose, 19/07/2022_