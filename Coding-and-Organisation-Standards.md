# Code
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


# In Unity
Things that happen in unity outside of coding itself.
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
* the broken object.
The breakable object must be set to active while broken object must be set to inactive. The breakable object must be placed in first position of the BreakObject parent to find its place in an array, while the broken object must be placed in the second position.<br/>
If the object is also to be knocked, then its tag must be set to 'finish'.

The Requirements of technology in the game regarding what is needed to be put in, and how. Should be mostly touched by Patrick.