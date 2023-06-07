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
flowchart TD
    A[Start] --> B[Set BatterySlider]
    B --> C[Set currentBattery]
    C --> D[Update BatterySlider]
    D --> E[Check IsDraining]
    E -- No --> F[End]
    E -- Yes --> G[Check currentBattery]
    G -- Not 0 --> H[Decrease currentBattery]
    G -- 0 --> F
    H --> I[End]
    A --> J[Check ChargingStation]
    J -- Not ChargingStation --> F
    J -- ChargingStation --> K[Check IsCharging]
    K -- Not true --> F
    K -- true --> L[Check currentBattery]
    L -- Less than max --> M[Increase currentBattery]
    L -- Greater than or equal to max --> F
    M --> N[End]

~~~

### UV Flashlight
In the game, the battery guy's UV flashlight reveals hidden stains and filth that are not visible to the naked eye. This creates a unique dynamic where the players must communicate and work together to clean these invisible areas effectively.

The asymmetry arises from the different roles of the players. While the vacuum guy focuses on physically cleaning, the battery guy takes on the task of using the UV flashlight to detect hidden filth. This distinction in roles creates a sense of interdependence and cooperation. The UV flashlight mechanic encourages players to communicate and strategize their actions. They need to share information about the location of hidden stains and coordinate their efforts to ensure thorough cleaning. This fosters social interaction and reinforces the importance of teamwork in achieving the shared goal of cleaning.

### Battery Charging Points
As the players progress through the game levels, they will encounter these Charging Points at regular intervals or specific locations.  

When the battery guy's energy level runs low, the players must navigate their way to the nearest Charging Point. Upon reaching the Charging Point, the battery guy connects to one of the available charging ports, initiating the recharging process. 

The Battery Charging Points emphasize the asymmetry between the two players, with the vacuum guy focusing on cleaning tasks while the battery guy manages power supply and recharging. This highlights the unique roles of each player and enhances the asymmetric gameplay experience.

Players must work together in a cooperative manner to reach the nearest Charging Point as the battery guy's energy depletes. This shared objective encourages players to communicate & collaborate.

## Cable/Rope
The players are connected via a cable/rope, this ensures so that the players always stay together and cannot split up, meaning communication is being forced on the players so that they can navigate the level efficiently.

Our first idea was to make the rope physics based with rigidbodies and joints, which turned out to be harder than expected for the reason being very buggy rope physics. After trying and doing multiple tests with multiple physics-based ropes, we decided to keep the rope simpler. The simpler idea involved using a line renderer, rendering a straight line from point a(a player) to point b(another player), the rope script also includes a max rope length with constraints, which allows us to keep the players from moving further away from each other when the rope reaches it's max set length.

Update(): This function is called every frame. It updates the positions of the players, calculates the distance between them, and adjusts the position of BatteryGuy if the distance exceeds the maxLength. It also handles the walking capability and speed adjustments of the players based on the distance between them.
LateUpdate(): This function is called after all Update methods have been called. It checks if VacuumGuy and BatteryGuy are not assigned yet and finds the objects with the specified names to assign them as targets.

## Level Design
### Tight Spaces
The battery guy, a character specifically designed for tight spaces, possesses unique abilities that allow him to navigate the environment in a way that no other player can. Equipped with a compact size and nimble movements, he can easily slip into narrow gaps, crawl through ventilation shafts, or squeeze into confined areas that are inaccessible to the other player.

This creates an asymmetric gameplay element where players have different roles or gameplay types within the same game environment. While one player focusses on cleaning, the battery guy specializes in navigating confined areas. This distinction encourages players to work together, leveraging their individual strengths to overcome obstacles and progress through the game. Making sure players will need to communicate and work together will still having their own task/abilities.

### Mechanical Doors
The battery player, with their compact size and nimble movements, can maneuver through narrow gaps and crawl into confined areas that the other player cannot access. Within these tight spaces, the battery player must locate hidden switches or buttons that control the mechanical doors. Their role is crucial in unlocking these doors and allowing the players to progress further in the game.

The inclusion of mechanical doors creates distinct roles, necessitating cooperation and communication to overcome challenges. By embracing these mechanics, the game provides an engaging experience that emphasizes teamwork and encourages social interaction.
