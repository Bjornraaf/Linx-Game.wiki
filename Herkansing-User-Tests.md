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

``` 
The testers were initially impressed by the game's art style. While navigating the start menu, they discovered the tutorial screen but accidentally skipped it without reading it in its entirety. This may have been due to the colour of the highlighted buttons and the excessive amount of text on the screen. Additionally, they overlooked the instructions on the join-in screen for the controller.

However, the game's straightforward movement and button layout made it relatively easy for them to understand. They did encounter confusion when the Vacuum no longer functioned, but they quickly realized they needed to recharge the battery at the designated Recharge Spots. The testers also commented that controlling the battery player felt like manipulating a ragdoll because the larger player did not slow down while dragging it. While exploring the level, they encountered the following bugs:

* UVFlashlight glass objects could be picked up when the light wasn't on them.
* Big player can drag battery player through walls with the rope.
* One object kept moving when the Vacuum was not near it.
* ScoreSlider didn't show the current score.

The Testers seemed to enjoy the game, they were making jokes, played around with the new features in the game (Rope, Recharge Spot, & Buttons) and seemed to communicate a lot more than other versions of the game. 
```

## Summary:
Compared to the last user test a few changes have been made:
* The Big player has been slowed down whilst he is dragging the Battery player.
* The ScoreSlider has been changed to a text-based score.
* The Glass objects can no longer be picked up when the light is not on them.
* The Vacuum has been given made more powerful & has been given visual feedback in the form of a particle effect.

The testers did read the tutorial completely but didn't like that you need to specifically need to do it with a mouse. The Tester did actively read the join-in instructions. They were moving through the level it quickly became pretty clean they read the instructions. They started moving through the level with a purpose and cleared rooms like they were nothing. 

The communication seems even more present than in the test before. They did happen to get a little stuck behind a body in the bedroom. They were also actively wondering if you could do something with the bodies that were scattered around. At the end of the game, one tester saw some glass that was left and got a little too eager. While trying to get it the timer unfortunately ran out & sadly ended up getting caught by the police.

## Positive Feedback:
* The testers seemed to understand the game fairly quickly after reading the tutorial before the game.
* The testers communicated more than all the other times, this is probably because we made sure the vacuum slows down when it was pulling the battery. 
* The testers agreed that the UV light is a great addition to the game, also fitting with the idea of it being a crime scene.
* This time, the testers completely read the tutorials, making it easier for them to understand the game.
* The players technically had enough time to get away with almost all of it cleaned, but a poor choice by them to get "that one last piece" made them 
  fail, running out of time.

## Negative Feedback:
* The testers expected the objects found by the UV light to stay revealed for a short time afterwards, making them easier to pick up and find.
* The testers expected that they had to do something with the bodies since the opening menu screen has the vacuum player holding a dead person.
* The main menu should be accessible by only using your controller, not just the mouse.
* There should be more audio added since the current game lacks any sort of auditory feedback for what the players are doing at the time.
* The players found the amount of battery the battery character holds a little bit low, resulting in many recharge trips, maybe consider giving the 
  battery guy more maximum charge and a faster recharge time.

## Action Points:
* **Reveal objects found by UV light for a short duration:** Implement a mechanic where objects revealed by the UV light stay visible for a certain 
    period, making it easier for players to locate and pick them up.
* **Add audio feedback:** Implement more audio cues and feedback to provide players with auditory information about their actions and progress in the 
    game. This could include sound effects for cleaning, picking up objects, and other relevant interactions.
* **Clarify the purpose of dead bodies in the game:** 
  * Either Update the home screen or add a brief tutorial section that explicitly explains the role of dead bodies in the game. Make it clear that the 
    vacuum holding a dead body on the home screen is purely for thematic purposes and does not indicate any gameplay interaction with the bodies. This 
    will help manage player expectations and avoid confusion during gameplay.
  * Or explore ways to incorporate the dead bodies into the gameplay to meet player expectations and enhance immersion. Consider the following 
    possibilities:
      * **Evidence collection:** Assign a specific objective or task related to the dead bodies, such as collecting evidence from them. Players can use 
          the vacuum or other tools to search for and retrieve important items or clues from the bodies.

b. Forensic analysis: Create a gameplay mechanic where players can examine the bodies for forensic analysis. This could involve using specific tools or interacting with the bodies to gather information, solve puzzles, or uncover additional narrative elements.
* The players thought the duration of the battery was too short, taking a bit of the flow out of the game, maybe consider giving the battery more charge.
* **Adjust battery character mechanics:** Increase the maximum charge capacity for the battery character or reduce the recharge time to address the 
    feedback about frequent recharge trips. This will provide players with more flexibility and reduce potential frustration during gameplay.

**Gameplay usertest footage 2:** [Video](https://drive.google.com/file/d/1qwBHLqmhjUyDXoq_wQXsYmqZIQyCY1au/view)
