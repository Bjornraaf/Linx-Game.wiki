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
### Battery
The Battery player holds a Battery script, which makes it responsible for managing the battery level of the battery player and ensures that it drains or charges when the neceessary conditions are met.

Since we already had a stamina script that we did not need for two players anymore and came up with the battery idea, we decided to refactor it so that we could reuse the code in order to make the battery script.

~~~mermaid
~~~

### UV Flashlight
The battery player is equipped with a special UV Flashlight, which makes the player able to expose invisible/hidden filth. While the hidden filth is exposed, the vacuum guy will be able to suck it up, adding points to the overall score. The filth will only be able to be picked up while it is exposed by the UV flashlight. If it is not exposed and is hidden, it will be impossible to suck it up by the vacuum guy. This mechanic adds asymmetry to the game and also forces the players to communicate and to work together to progress further through the level.

### Battery Charging Points
Besides powering the vacuum and keeping track of the battery levels, the player using the battery guy is also responsible for charging the battery when it is empty, so that the players can continue cleaning the filth after the battery is charged again.

When the battery guy's energy level runs low, the players must navigate their way to the nearest Charging Point. Upon reaching the Charging Point, the battery guy connects to one of the available charging ports, initiating the recharging process. 

The Battery Charging Points emphasize the asymmetry between the two players, with the vacuum guy focusing on cleaning tasks while the battery guy manages power supply and recharging. This highlights the unique roles of each player and enhances the asymmetric gameplay experience.

Players must work together in a cooperative manner to reach the nearest Charging Point as the battery guy's energy depletes. This shared objective encourages players to communicate & collaborate.

## Cable/Rope
The players are connected via a cable/rope, this ensures so that the players always stay together and cannot split up, meaning communication is being forced on the players so that they can navigate the level efficiently.

Our first idea was to make the rope physics based with rigidbodies and joints, which turned out to be harder than expected for the reason being very buggy rope physics. After trying and doing multiple tests with multiple physics-based ropes, we decided to keep the rope simpler. The simpler idea involved using a line renderer, rendering a straight line from point a(a player) to point b(another player), the rope script also includes a max rope length with constraints, which allows us to keep the players from moving further away from each other when the rope reaches it's max set length.

## Level Design
### Tight Spaces
The battery player is significantly smaller than the Vacuum guy, which allows him to fit into smaller spaces containing buttons/switches that allow the player to open locked mechanical doors, allowing the players to continue through the level to clean it. Despite the players still being connected by a cable. The battery player can reach far enough into the tight spaces to activate the switch/button in them.

This creates an asymmetric gameplay element where players have different roles or gameplay types within the same game environment. While one player focusses on cleaning, the battery guy specializes in navigating confined areas. This distinction encourages players to work together, leveraging their individual strengths to overcome obstacles and progress through the game. Making sure players will need to communicate and work together will still having their own task/abilities.

### Mechanical Doors
The game features Mechanical doors, which are usually locked and can only be opened by making the battery player crawl into tight spaces, where the switch/button is located.

The inclusion of mechanical doors creates distinct roles, necessitating cooperation and communication to overcome challenges. By embracing these mechanics, the game provides an engaging experience that emphasizes teamwork and encourages social interaction.
