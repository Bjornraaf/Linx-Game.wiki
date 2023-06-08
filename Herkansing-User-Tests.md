# User-Test 1 
**By Bjorn, Patryk, Ties.**
<br>
Name testers: Ingmar & Dirk
<br>
Date: 07-06-2023
<br>
Version: 3.1.2

## Summary:
The testers were initially impressed by the game's art style. While navigating the start menu, they discovered the tutorial screen but accidentally skipped it without reading it in its entirety. This may have been due to the colour of the highlighted buttons and the excessive amount of text on the screen. Additionally, they overlooked the instructions on the join-in screen for the controller.

However, the game's straightforward movement and button layout made it relatively easy for them to understand. They did encounter confusion when the Vacuum no longer functioned, but they quickly realized they needed to recharge the battery at the designated Recharge Spots. The testers also commented that controlling the battery player felt like manipulating a ragdoll because the larger player did not slow down while dragging it. While exploring the level, they encountered the following bugs:

* UVFlashlight glass objects could be picked up when the light wasn't on them.
* Big player can drag battery player through walls with the rope.
* One object kept moving when the Vacuum was not near it.
* ScoreSlider didn't show the current score.

The Testers seemed to enjoy the game, they were making jokes, played around with the new features in the game (Rope, Recharge Spot, & Buttons) and seemed to communicate a lot more than other versions of the game. 

## Positive Feedback:
* The game has a visually appealing design that gives the impression of a Steam-worthy game.
* Testers quickly figured out the simple movement and button layout, indicating an intuitive control scheme.
* Testers communicated more compared to previous versions of the game.

## Negative Feedback:
* The tutorial screen was skipped without being fully read, likely due to the colour of highlighted buttons and the amount of text on the screen. This 
  suggests that the tutorial may need improvement to capture users' attention and guide them effectively.
* The instruction on the join-in screen for the controller was also skipped, indicating a potential issue with the clarity or visibility of instructions.
* Lacking Visual Feedback on multiple fronts to make it clear to the player what exactly is happening.
* Testers Felt like the other player wasn't necessary because of UVFlashlight Glitch.


## Action Points:
* **Tutorial Improvement:** Revise the tutorial screen to make it more engaging, visually appealing, and easier to understand. Consider reducing the amount 
  of text and using clearer instructions or visual cues to draw attention to important elements.
* **Instruction Clarity:** Enhance the visibility and clarity of instructions on the join-in screen for the controller. Ensure that users can easily 
  understand and follow the instructions without missing important information.
* **Bug Fixing:**
  * **Battery Player Dragging:** 
    * **Battery Ragdoll:** Address the issue where the battery player feels like a ragdoll when being dragged by the Big player. Implement a mechanism to 
      slow down the Big player when dragging the battery player to improve the overall gameplay experience.
    * **Wall Clipping:** Address the issue where the battery player can be dragged through walls by the Big player, Implement collision detection between 
      the rope and the walls to prevent the rope/player from passing through them.
  * **UVFlashlight:** Address the issue where glass objects can be picked up when the light is not on them. Modifying the code responsible for the 
    interaction. Don't forget to test the updated code thoroughly and deploy the fix for further validation.
  * **Vacuum Eternal Movement:** Fix the issue of the object's movement continuing when the Vacuum is not near it. You could do this by modifying the code responsible for controlling the movement of the object and try Implementing/rewriting a condition to disable the player's movement when the Vacuum is not in proximity. Don't forget to test the updated code and deploy the fix for further validation.
  * **Score printing:** Ensure that the ScoreSlider accurately displays the current score by reviewing and modifying the code responsible for updating and displaying the score. If it is not possible to fix this within the time think about going back to a simple text-based score. Don't forget to test the updated code to confirm the accurate score display.

**Gameplay usertest footage 1:** [Video](https://drive.google.com/file/d/1GRdjiWcdt544mthxAkJW2zY-Ggpm9wLH/view)


***


# User-Test 2 
**By Bjorn R., Patryk, Ties.**
<br>
Name testers: Bjorn O. & Jaimy
<br>
Date: 08-06-2023
<br>
Version: 3.2.1

## Summary:
...

## Positive Feedback:
* The testers seemed to understand the game fairly quickly after reading the tutorial before the game.
* The testers communicated more than all the other times, this is probably because we made sure the vacuum slows down when it's pulling the battery. 
* The testers agreed that the UV light is a great addition to the game, also fitting with the idea of it being a crime scene.
* This time, the testers completely read the tutorials, making it easier for them to understand the game.
* The players technically had enough time to get away with almost all of it cleaned, but a poor choice by them to get "that one last piece" made them 
  fail, running out of time.

## Negative Feedback:
* The testers expected the objects found by the UV light to stay revealed for a short time afterwards, making it easier to pick up and find.
* The testers expected that they had to do something with the bodies since the opening menu screen has the vacuum player holding a dead person.
* The main menu should be accessible by only using your controller, not just the mouse.
* There should be more audio added since the current game lacks in any sort of auditory feedback for what the players are doing at the time.
* The players found the amount of battery the battery character holds a little bit low, resulting in many recharge trips, maybe consider giving the 
  battery guy more maximum charge and a faster recharge time.

## Action Points:
* Players missed some auditory feedback for the things they were doing, maybe add more sounds to the game.
* Players were expecting to have to do something with the dead bodies around the map since the home screen has the vacuum holding a dead body.
* The players thought the duration of the battery was too short, taking a bit of the flow out of the game, maybe consider giving the battery more charge.

**Gameplay usertest footage 2:** [Video](https://drive.google.com/file/d/1qwBHLqmhjUyDXoq_wQXsYmqZIQyCY1au/view)
