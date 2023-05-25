# Introduction
Our technical design document is an essential tool for project success. It guides the implementation process, fosters collaboration, helps manage scope and risks, and establishes a foundation for future maintenance. With this document, we can confidently navigate the development journey, knowing that our technical systems have been meticulously planned and designed to meet the project's objectives.

# Technical design
The technical design of this game can be split up into a few different parts:
* [PlayerController](https://github.com/Bjornraaf/Linx-Game/wiki/Technisch-Ontwerp#PlayerController)
* [PushCheck](https://github.com/Bjornraaf/Linx-Game/wiki/Technisch-Ontwerp#PushCheck)
* [Stamina](https://github.com/Bjornraaf/Linx-Game/wiki/Technisch-Ontwerp#Stamina)
* [FilthSpawner](https://github.com/Bjornraaf/Linx-Game/wiki/Technisch-Ontwerp#FilthSpawner)

## PlayerController
The script utilizes input from the player through a keyboard, controller, or other input devices. It listens for player input related to movement and ability activation. The player can move in different directions by controlling the character's velocity. The character's stamina is managed by accessing the Stamina and StaminaScriptableObject references. The script checks the current stamina level and determines whether the character can perform certain actions. If the stamina level is low, the character cannot activate abilities or move, and a revival process is initiated.

The character's animation is controlled using an Animator component referenced by PlayerAnimator. The script updates the animation states based on the character's movement. When the character moves, the "IsRunning" parameter is set to true, triggering the running animation.

The script includes a Revive function that determines whether the character requires a long or short waiting period. It uses sphere-based overlap checks to detect nearby colliders, indicating the presence of other objects or characters. Depending on the number of colliders detected, the script initiates the appropriate revival process. The script also includes coroutine-based logic to handle waiting periods for revival. It starts a coroutine that waits for a specified duration before reviving the character, ensuring that the revival process occurs after the designated time has elapsed.

## PushCheck
PushCheck is responsible for performing a range check operation within the game. It is designed to determine the presence both characters within a certain distance from the object that contains this script.

Using the Unity game engine's physics system, the script utilizes a sphere-based overlap check. It creates a sphere around the object's position and checks for any colliders that intersect with it. The size of the sphere is determined by a "MaxDistance", which can be adjusted in the script's parameters. Upon detecting colliders within the specified range, the script retrieves the attached CapsuleCollider component from each collider. It then enables or disables the capsule collider based on the number of player in range. If more than one collider is detected, indicating the presence of multiple players, all associated capsule colliders are enabled. Conversely, if no colliders or only one collider is found, the capsule collider(s) is/are disabled.

## Stamina

## Filth Spawner
