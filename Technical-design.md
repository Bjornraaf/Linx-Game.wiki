# Introduction
Our technical design document is an essential tool for project success. It guides the implementation process, fosters collaboration, helps manage scope and risks, and establishes a foundation for future maintenance. With this document, we can confidently navigate the development journey, knowing that our technical systems have been meticulously planned and designed to meet the project's objectives.

# Technical design
The technical design of this game can be split up into a few different parts:
* [PlayerController](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#PlayerController)
* [Cleanable Spot](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#Cleanable-Spot)
* [PushCheck](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#PushCheck)
* [Stamina](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#Stamina)
* [FilthSpawner](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#FilthSpawner)
* [Player Input/Controller Scheme](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#PlayerInputControllerScheme)
* [Co-Op](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#CoOp)
* [PlayerJoinManager](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#PlayerJoinManager)
* [PropPlaceback](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#PropPlaceback)
* [PlayerAreaDetector](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#PlayerAreaDetector)
* [Camera Movement](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#Camera-Movement)
* [Multiplayer Cleanup](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#Multiplayer-Cleanup)
* [Timer](https://github.com/Bjornraaf/Linx-Game/wiki/Technical-design#Timer)

## PlayerController
The script utilizes input from the player through a keyboard, controller, or other input devices. It listens for player input related to movement and ability activation. The player can move in different directions by controlling the character's velocity. The character's stamina is managed by accessing the Stamina and StaminaScriptableObject references. The script checks the current stamina level and determines whether the character can perform certain actions. If the stamina level is low, the character cannot activate abilities or move, and a revival process is initiated.

![PlayerController](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PlayerController.JPG)

The character's animation is controlled using an Animator component referenced by PlayerAnimator. The script updates the animation states based on the character's movement. When the character moves, the "IsRunning" parameter is set to true, triggering the running animation.

The script includes a Revive function that determines whether the character requires a long or short waiting period. It uses sphere-based overlap checks to detect nearby colliders, indicating the presence of other objects or characters. Depending on the number of colliders detected, the script initiates the appropriate revival process. The script also includes coroutine-based logic to handle waiting periods for revival. It starts a coroutine that waits for a specified duration before reviving the character, ensuring that the revival process occurs after the designated time has elapsed.

There was an [older version](https://github.com/Bjornraaf/Linx-Game/blob/f516fd18a3ed7525b5b09915270288f206620521/Assets/Code/Scripts/Player/PlayerController.cs) with a few extra features of this script which was later removed, because of the bugs and glitches it created in the game. The new version introduces a simplified and more focused version of the player controller script with stamina management and revival mechanics, while the old script includes more complex movement features like grabbing and looking around which make the player walk through objects and walls. [Later versions](https://github.com/Bjornraaf/Linx-Game/blob/f6fca073f8e73fe5ecb22ddc98890dcc67d793c1/Assets/Code/Scripts/Player/PlayerController.cs) with other additions, like being picking up other players and jumping that were all deemed unnecessary or gave to many issues or glitches.

## Cleanable Spot
The Cleanable script is responsible for managing the cleaning functionality of an object in the game. It allows the player to interact with the object and gradually clean it by applying a dirt brush texture. 

Upon initialization, the script sets up the necessary textures and materials for the cleaning process. It calculates the total amount of dirt present on the object based on the DirtMaskTexture provided, which serves as a representation of the dirt distribution. During the game update, the Clean() function is called to perform the cleaning operation. It checks the remaining dirt amount and determines if the object should be deactivated if there is no more dirt present.

The script tracks the position of the player and detects the point of contact with the object using raycasting. It maps the texture coordinates of the contact point to the corresponding pixels on the DirtMaskTexture. By comparing the distance between the current and last paint positions, the script prevents the player from painting too closely, ensuring a more realistic cleaning experience.

The cleaning process involves iterating over the pixels within the brush area and updating the DirtMaskTexture accordingly. The colour values of the brush and the existing dirt mask are used to calculate the amount of dirt to be removed from each pixel. The dirt amount is subtracted, and the colour of the pixel is updated to reflect the cleaning progress. The DirtMaskTexture is then applied to the material, visually reflecting the cleaning changes. The amount of remaining dirt is calculated as a percentage and can be used for displaying progress or triggering other game events.

This script eventually got removed in favour of an easier and more performed [version](https://github.com/Bjornraaf/Linx-Game/blob/develop/Assets/Code/Scripts/Cleaning/FilthStain/FilthStain.cs). The main issue whilst using this script was the performance it something could bring down the FPS to 30. Also, usability became a big issue because of the shader we used, because for every different object we used a new shader needed to be made to track the progress of only that object.

## PushCheck
PushCheck is responsible for performing a range check operation within the game. It is designed to determine the presence of both characters within a certain distance from the object that contains this script.

![PushCheck](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PushCheck.JPG)

Using the Unity game engine's physics system, the script utilizes a sphere-based overlap check. It creates a sphere around the object's position and checks for any colliders that intersect with it. The size of the sphere is determined by a "MaxDistance", which can be adjusted in the script's parameters. Upon detecting colliders within the specified range, the script retrieves the attached CapsuleCollider component from each collider. It then enables or disables the capsule collider based on the number of players in range. If more than one collider is detected, indicating the presence of multiple players, all associated capsule colliders are enabled. Conversely, if no colliders or only one collider is found, the capsule collider(s) is/are disabled.

## Stamina
![Stamina](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/Stamina.JPG)

The Stamina script is responsible for managing and displaying the stamina of a character in the game. It uses a UI slider component to visually represent the stamina level. Upon initialization, the script sets the maximum value of the stamina slider based on the provided MaxStamina value. It also initializes the current stamina value to match the maximum stamina value. The UseEnergy function is called to update the stamina level. It takes a boolean parameter, isDraining, which indicates whether the character is currently using energy or not.

If IsDraining is true, the script decreases the current stamina value over time based on the DecreaseValue. The stamina value is reduced by a certain amount per second (based on Time.deltaTime) as long as the current stamina is not already zero. If IsDraining is false, the script increases the current stamina value over time. The stamina value is gradually increased (at a slower rate than decreasing) as long as the current stamina is below or equal to the maximum stamina value.

## Filth Spawner
![Filth Spawner](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/FilthSpawnerEditor.JPG)<br>

The FilthSpawner script controls the spawning of objects in the game. It manages the settings related to spawning, raycasting, and spawn constraints.
The script utilizes a ray cast to detect the ground surface within a specified range. Based on the spawn chance defined, it randomly determines whether an object should be spawned at a particular position on the ground. If the conditions are met, it instantiates a random object from a list of available spawn objects at the detected ground position.

The script iterates over a grid defined by minimum and maximum spawn positions, with a specified distance between each grid point. It checks for valid ground positions using raycasting and generates random numbers to determine the chance of spawning an object at each position.
Additionally, the script keeps track of the total number of spawned objects using the ScoreScriptableObject, allowing for scoring or tracking purposes within the game.

## Player Input

For our game, we decided to use Unity's New Input System, because of its ease of use, and since it's easy to make a Universal Scheme for every kind of controller/device it was the best option.

![Player Input](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PlayerInput.png)

## Co-Op
For the Co-Op part of our game, we decided to use Unity's Player Input Manager, because it makes it easy to set up any kind of game and make it possible to play it with multiple users on the same device. It also seamlessly works with Unity's Input System. 

![Co-Op](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PlayerInputManager.png)

Because our game needed more than 1 player prefab and spawn point, we had to make a custom script that accompanies the Player Input Manager to make that possible. More information about the <a href="https://github.com/Bjornraaf/Linx-Game/wiki/Technisch-Ontwerp#PlayerJoinManager">PlayerJoinManager</a> below.

## Player Join Manager
![Player Join Manager](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PlayerJoinManager.png)<br>
We needed to make a script that would accompany Unity's Player Input Manager, so that every player that joins in has a different character/ability, did not spawn on top of each other, and the players would have a "press to join" prompt to start the game.

The PlayerJoinManager script is responsible for managing some variables of Unity's Player Input Manager, it changes the PlayerPrefab for each player that joins the game so that every player has their character/ability and changes each player's spawn location so that they do not spawn on top of each other(to prevent bugs).

The script also makes use of the Timer Script. Each player has their own "Press to join/play" HUD prompt, once a player joins, their corresponding prompt turns off. Once the required amount of players has joined the game, the script sets the TimerOn bool of the TimerScript to true, so that the timer starts and the game can begin.

## Prop Placeback
Because one of the goals of the game was to place back furniture in the right position, we had to make the PropPlaceback scripts. The PropPlaceback and PropPlacebackVariabless scripts are responsible for handling the placement of furniture or objects in the game. It provides functionality to replace a placeholder ghost object with a solid object once the target object is in place.

![Prop Placeback Var](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PropPlacebackVarScript.PNG)
![Prop Placeback](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PropPlacebackScript.PNG)

The script uses a collider and a visual ghost/transparent model of the TargetObject to check if the TargetObject enters its area, once it does enter the area, the ghost model fades and the TargetObject is moved to the precise position that it is intended to stand in.

## Player Area Detector
Since the goal of the game is to clean up as much as you can and get to a getaway spot before the timer runs out and the cops catch you, We made the PlayerAreaDetector script, 

![PlayerAreaDetectorScript](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/PlayerAreaDetectorScript.PNG)

It uses a collider to check whether the amount of players in the area is equal to the total number of current players in the game.

## Camera movement
Since the game is a co-op game with only one display running, we need to allow the players to see themselves in the game at all times to make sure the players can see what they're doing.

![CameraControl](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/Camera%20Controller.png)

The camera zooms in and follows the targets with the tagged player, the camera follows the players by calculating the centre point of all the players, making sure the camera is exactly in the centre of the two players, the script also uses a smooth damp function to smoothly move the camera towards the new position. The Zoom method calculates the appropriate field of view for the camera based on the distance between the targets, using some calculations to smoothly transition between the zoom levels.

## Multiplayer cleanup
Because the idea for the game was to have the two players clean everything up together, so to force the players to work together to clean up the crime scene we've implemented a mechanic that forces the players to both clean up both types of filth, the garbage being cleaned up by first being hit by the Mop and then being sucked up by the Vacuum, the blood stains being cleaned up by first being hit by the Vacuum and then being fully cleaned up by the Mop. This forces players to work together to clean everything.

![CleanupGarbage](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/GarbagePatch.png)

## Timer
To create the high-pressure environment we were looking for in the game we have added a timer, forcing the players to work fast and precise to avoid running out of time. when the time is almost over the game will get a red and blue glow on the screen to simulate the police getting closer as you run out of time to add to the pressure.

![Timer](https://github.com/Bjornraaf/Linx-Game/blob/develop/Images/Timer.png)