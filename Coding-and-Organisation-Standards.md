# Code
Code is to be done in C# and shaders are to be constructed through a mix of visual scripting and HLSL coding.
## Naming Conventions
### Variables
Variables in scripts should maintain a camel Case format.<br/>
**Ex:**
* Activepoints X
* activepoints X
* activePoints O

### Methods
Methods in scripts should maintain a Pascal Case format.<br/>
**Ex:**
* AmountofCatsPresent() X
* Amountofcatspresent() X
* amountOfCatsPresent() X
* AmountOfCatsPresent() O

### Scripts
Scripts should be titled accurately, in Pascal Case format. The title should describe the function accurately.<br/>
**Ex:**
* DoThing X
* breakobject X
* Breakobject X
* breakObject X
* doThing X
* BreakObject O

# In Unity
Things that happen in unity outside of coding itself.<br/>
PLAYER MUST BE TAGGED WITH PLAYER
## Sprites
Sprites are applied to an empty gameobject with a sprite-render.<br/>
Import sprites into the game by copying it into the Sprites folder.<br/>
After bringing in the PNG (no background), select it, and make sure that the 'Texture Type' is set to 'Sprite(2d or UI)'.<br/>
To meet the style-guide's size template, when importing a sprite into Unity, it should be scaled up by a factor of 2.<br/>
## Organisation
Scenes should be kept in Assets/Scenes<br/>
Scripts other than GameManager should be kept in Assets/Scripts<br/>
Prefabs should be kept in Assets/Prefabs<br/>
Materials should be kept in Assets/Materials<br/>
Sprites and spritesheets should be kept in Assets/Materials/Sprites<br/>
The folder Assets/TextMeshpro should be left to itself as it allows text to work.<br/>
GameManager.cs should be kept in Assets
## Editing Prefabs
### Breakable Objects
When creating a new prefab breakable object, there must be an empty gameobject with a collider trigger on it. This is then parent to two other gameobjects:
* the breakable object, and
* the broken object.<br/>
The breakable object must be set to active while broken object must be set to inactive. The breakable object must be placed in first position of the BreakObject parent to find its place in an array, while the broken object must be placed in the second position.<br/>
If the object is also to be knocked, then its tag must be set to 'finish'.
### Pickup Objects
When creating a new prefab object that is to be picked up, it is to be an empty gameobject with a spriterenderer added to it. There should also be a Box Collider attached and a rigidbody. Finally, there should be a PickupItem script attached.
### Knockable Objects
Knockable objects should be any mesh required with a rigidbody attached, as well as 2 Box Colliders. One of these box colliders should be larger than the mesh and also set to be a trigger. 
### Player
This section will under construction for a while. <br/>
To create and edit the PlayerFolder prefab, there should be an empty gameobject to act as the player controller's container. PlayerFolder remains empty while holding Player as a child. Player should contain 7 component: Transform, Box collider, Box Collider that is larger and set to a trigger, a rigidbody with full rotational constraints, the movement script, the knocks script, and the animovement script. Player should then contain three children:
1. Hold
2. Sprite (with the player sprites attached.)
3. Main Camera<br/>
The child "Hold" of the Player object should be empty other than the transform. The Hold transform should be set so that any sprites will look like they are touching the player's main sprite if they are the child of Hold.<br/>
The child "Sprite" of the Player object should contain four components: Transform, Sprite Renderer with the appropriate player sprite, Animator with Controller "Front", and the Animovement script. This object should be rotated so that it is facing toward the camera child so as to avoid flatness. <br/>
The Main Camera should be at a generally high angle compared to the rest of the level. The camera should always be located so that the sprites do not feel too flat. 
### Enemy
**Enemy Animations**<br/>
Animators should be applied to the top of the hierarchy of an enemy. The appropriate character's animation controller should then be added. The animation controller should contain four animation clips - Front, Back, Left, Right. Each animation should contain five keyframes at intervals of 15 from each other up to the 60 second mark. The first, third, and fifth keyframe should be with both feet down regardless of the direction that they are facing. These keyframes should be changing the sprite of the first child of the highest part of the hierarchy's sprite renderer. ![animator](https://user-images.githubusercontent.com/101612940/195281191-9b25652b-4020-4919-a0c6-4a8d1b514d5c.PNG)
The animation controller should look something like this, as which animation is playing will be controlled by script. All animations should be on the baselayer of the animation controller. Visual order does not particularly matter, as long as things are still readable, and the clips are appropriately titled. When creating the clips for the left and right animations, please make sure to flip which sprites you are using from your character as the way this game works is technically opposite to how transforms typically would. <br/>


The Enemy prefab is under massive construction at the moment - adding navmesh to the enemies.<br/>
The patrol enemy Prefab should look like this in hierarchy:
![patrolprefab](https://user-images.githubusercontent.com/101612940/195282641-2973d2e3-dd6b-4e87-9817-fdff3b7b07f8.PNG)
![patrolprefab1](https://user-images.githubusercontent.com/101612940/195282859-c586f826-abc3-484e-b2c7-1038c494c788.PNG)
![patrolprefab2](https://user-images.githubusercontent.com/101612940/195282979-ae0da4b0-513d-4814-a049-6284d34ff4c5.PNG)
![patrolprefab3](https://user-images.githubusercontent.com/101612940/195283130-6f8c8855-764a-4d61-871a-9b440cc8c58f.PNG)
![patrolprefab4](https://user-images.githubusercontent.com/101612940/195283232-dac63fbc-e00e-4566-8a0e-f2cae4f3af7b.PNG)
![patrolprefab6](https://user-images.githubusercontent.com/101612940/195283415-14726484-95d0-49dd-8b26-4a9666f6692f.PNG)
![patrolprefab7](https://user-images.githubusercontent.com/101612940/195283511-d56cd104-963c-44b9-97de-adfae9ca531c.PNG)
With variable amount of points over 2.<br/>
The animation should follow this pattern:
![animation](https://user-images.githubusercontent.com/101612940/195504445-d7f7f599-0ca6-48b1-92b7-253712f391b8.PNG)


To create an Enemy prefab, there should be an empty gameobject as a container with the script Enemy attached. The first child in this Enemy Folder should be a sprite with a box collider, rigidbody, and Enemy1 script attached.<br/>
The rest of the children can then be empty gameobjects. These are 'points'. They determine where an Enemy will patrol. Points are simple transforms with box colliders set to be triggers attached.<br/>
**Patrols**<br/>
As many points as needed for the patrol can be added to the prefab, as long as they come in child slots starting at 2. There should not be a point where the Enemy starts, this will send them to their second point instead of their first. If there is to be an enemy that patrols two points, make sure they are off the screen when the level starts so that they will not be seen moving to their first position as they should be placed a slight amount away from it. Make sure that a patrol will not end up making the Enemy intersect with another point while moving as this can mess things up. The speed variable changes how fast Enemies move through their patrols and chase. <br/>
**Cone of Vision**<br/>
The cone of vision is an empty gameobject that is a child of the enemy's main movement element - a sibling of the sprite. It needs a collider set to be a trigger, and the Enemy2 script applied to it. This element rotates depending on the motion of the movement agent, and detects what the enemy sees. It only happens on the patrol enemy.
**Chasing**<br/>
This is under construction<br/>
### Dialogue
Dialogue is used minimally, so there are three ways to trigger it. 
1. Loading in on level
2. Colliding with a _ prefab<br/>
3. Being close to the speaker and pressing E (interaction)<br/>
Dialogue objects require that the scene's dialogue text object be placed into the public variable 'dialogueText'. Under the 'The Dialogue' drop-down menu, open the 'sentences' menu, and add as many members of the array (with +) as there are boxes-worth of text. <Br/>
When using a collision trigger dialogue, always ensure that the collider is on the same y level as the player. 
### Cat
When putting together a Cat prefab for a level, one must ensure that a GameManager is also in the scene. The UI must also be set up. Underneath "WhatToGet", one must place the sprites (as UI images) as children. In the GameManager, one must set up the Missions script to have each of the items that are required to win the level. On the Cat script, the nextLVL int must be set to the next level in Scenes In Build.


The Requirements of technology in the game regarding what is needed to be put in, and how. Should be mostly touched by Patrick.