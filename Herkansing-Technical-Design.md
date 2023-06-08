# Introduction
Our technical design document is an essential tool for project success. It guides the implementation process, fosters collaboration, helps manage scope and risks, and establishes a foundation for future maintenance. With this document, we can confidently navigate the development journey, knowing that our technical systems have been meticulously planned and designed to meet the project's objectives.

# Technical design
The technical design of this game can be split up into a few different parts:

# Description of functions
The functional design of this Feature can be split up into a few different parts:
* **[Battery Player](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#Battery-Player)**
  * [UV Flashlight](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#UV-Flashlight)
  * [Battery](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#Battery)
  * [Battery Charging Points](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#Battery-Charging-Points)
* **[Cable/Rope](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#Cable)**
* **[Level Design](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#Level-Design)**
  * [Tight Spaces](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#Tight-spaces)
  * [Mechanical Doors](https://github.com/Bjornraaf/Linx-Game/wiki/Herkansing-Technical-Design#Mechanical-doors)

## Battery Player
### UV Flashlight
The battery player is equipped with a special UV Flashlight, which makes the player able to expose invisible/hidden filth. While the hidden filth is exposed, the vacuum player will be able to suck it up, adding points to the overall score. The filth will only be able to be picked up while it is exposed by the UV flashlight. If it is not exposed and is hidden, it is impossible to suck it up by the vacuum player.

The idea of how we could make this mechanic popped in our heads fairly quickly, we would use the same fov/angle value as the battery characters' light source, along with a set max distance that the hidden props could be exposed at. 
![UV Flashlight](https://imgur.com/meBMYVN.png)
~~~mermaid
graph TD;
    A((Start)) --> B{Initialization}
    B -- Yes --> C[Load Resources]
    B -- No --> D[Set Defaults]
    C --> E[Setup Scene]
    E --> F[Spawn Player]
    E --> G[Spawn Enemies]
    F --> H[Enable Player Controls]
    G --> H
    H --> I[Game Loop]
    I --> J[Check Game Over]
    J -- Yes --> K[Game Over Logic]
    J -- No --> L[Update Game]
    L --> M[Check Input]
    M -- Yes --> N[Handle Input]
    M -- No --> O[Apply Physics]
    O --> P[Check Collisions]
    P -- Yes --> Q[Handle Collisions]
    P -- No --> R[Update GameObjects]
    R --> S[Check Win Condition]
    S -- Yes --> T[Win Logic]
    S -- No --> I
    K --> U[Display Game Over Screen]
    U --> V{Restart Game}
    V -- Yes --> B
    V -- No --> X((End))
    Q --> W[Process Collision]
    W --> X
    W --> Y((End))

    style A fill:#42b983
    style Q fill:#f4a261
    style W fill:#f4a261

~~~

### Battery
The battery player is a walking battery, responsible for powering the vacuum player, forcing the player that is using the battery character to keep track of the battery levels. When the vacuum uses it's sucking ability, the battery will drain.

The Battery player holds a Battery script, which makes it responsible for managing the battery level of the battery player and ensures that it drains or charges when the necessary conditions are met.

Since we already had a stamina script that we did not need for two players anymore and came up with the battery idea, we decided to refactor it so that we could reuse the code in order to make the battery script.

![Battery](https://imgur.com/XrbYZ0b.png)

### Battery Charging Points
Besides powering the vacuum and keeping track of the battery levels, the player using the battery character is also responsible communicating with the other player when the battery is empty, so that the players can walk over to a charging station and can continue cleaning the filth after the battery is charged again.

We also used part of the old stamina script and refactored it to make the Recharging function.

## Cable/Rope
The players are connected via a cable/rope, this ensures so that the players always stay together and cannot split up, meaning communication is being forced on the players so that they can navigate the level efficiently.

Our first idea was to make the rope physics based with rigidbodies and joints, which turned out to be harder than expected for the reason being very buggy rope physics. After trying and doing multiple tests with multiple physics-based ropes, we decided to keep the rope simpler. The simpler idea involved using a line renderer, rendering a straight line from point a(a player) to point b(another player), the rope script also includes a max rope length with constraints, which allows us to keep the players from moving further away from each other when the rope reaches it's max set length.

![Cable](https://imgur.com/FyRSCnD.png)

## Level Design
### Tight Spaces
The battery player is significantly smaller than the Vacuum player, which allows him to fit into smaller spaces containing buttons/switches that allow the player to open locked mechanical doors, allowing the players to continue through the level to clean it. Despite the players still being connected by a cable. The battery player can reach far enough into the tight spaces to activate the switch/button in them.

We had to redesign our level and scale down the battery characters' colliders so that he could fit in tight spaces. 

### Mechanical Doors
The game has Mechanical doors, which are usually locked and can only be opened by making the battery player crawl into tight spaces, where the switch/button is located.

We made a very simple script that simply triggers an animation that opens a mechanical door.

![OpenDoor](https://imgur.com/VO3X0Of.png)