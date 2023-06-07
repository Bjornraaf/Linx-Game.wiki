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

### Cable/Rope

The players are connected via a cable/rope, this ensures so that the players always stay together and cannot split up, meaning communication is being forced on the players so that they can navigate the level efficiently.

Our first idea was to make the rope physics based with rigidbodies and joints, which turned out to be harder than expected for the reason being very buggy rope physics. After trying and doing multiple tests with multiple physics-based ropes, we decided to keep the rope simpler. The simpler idea involved using a line renderer, rendering a straight line from point a(a player) to point b(another player), the rope script also includes a max rope length with constraints, which allows us to keep the players from moving further away from each other when the rope reaches it's max set length.

~~~mermaid 
classDiagram;
    class Cable {
        - maxLength: float
        - VacuumGuy: Transform
        - BatteryGuy: Transform
        - LineRenderer: LineRenderer
        + Start()
        + Update()
        + LateUpdate()
    }
    class Transform
    class LineRenderer
    class GameObject
    class PlayerController
    
    Cable "1" --> "1" Transform: VacuumGuy
    Cable "1" --> "1" Transform: BatteryGuy
    Cable "1" --> "1" LineRenderer: LineRenderer
    Cable --> GameObject: find GameObject
    Cable --> PlayerController: adjust properties
~~~

## Battery Player

### UV Flashlight

The battery player is equipped with a special UV Flashlight, which makes the player able to expose invisible/hidden filth. While the hidden filth is exposed, the vacuum guy will be able to suck it up, adding points to the overall score. The filth will only be able to be picked up while it is exposed by the UV flashlight. If it is not exposed and is hidden, it will be impossible to suck it up by the vacuum guy. This mechanic adds asymmetry to the game and also forces the players to communicate and to work together to progress further through the level.

### Battery Amount/Powering the vacuum

The battery player is(surprisingly ;D) a walking battery, responsible for powering the vacuum guy, forcing the player that is using the battery guy to keep track of the battery levels. When the vacuum uses it's sucking ability, the battery will drain.

### Battery Charging

Besides powering the vacuum and keeping track of the battery levels, the player using the battery guy is also responsible for charging the battery when it is empty, so that the players can continue cleaning the filth after the battery is charged again.

### Tight Spaces

The battery player is significantly smaller than the Vacuum guy, which allows him to fit into smaller spaces containing buttons/switches that allow the player to open locked mechanical doors, allowing the players to continue through the level to clean it. Despite the players still being connected by a cable. The battery player can reach far enough into the tight spaces to activate the switch/button in them.

### Mechanical Doors

The game features Mechanical doors, which are usually locked and can only be opened by making the battery player crawl into tight spaces, where the switch/button is located.
