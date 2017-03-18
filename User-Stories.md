1. **Card:** As a player, I want to be able to choose the AI's difficulty, so that it isn't as easy to beat the computer.
  * **Conversation:** 
    * In easy mode, our AI will fire from top-to-bottom, left-to-right across the entire board until the game is over.
    * Should the user be able to toggle the difficulty mid-game? Or should a new game be required?
    * The computer must adhere to the player rules of Battleship. The computer cannot "cheat" by seeing the location of the player's board or ships.
  * **Confirmation:** 
    * There is a UI feature that allows the user to select the difficulty.
    * On easy mode, the AI places ships in static locations.
    * On easy mode, the AI follows a firing pattern that could result in winning the game.
    * On hard mode, the AI places ships in random locations.
    * On hard mode, after the AI hits a ship, it will fire at adjacent locations intelligently until the ship is sunk.
    * On hard mode, after the AI has sunk all ships it has hit, it will fire randomly (as if in easy mode).

-----

2. **Card:** As a player, I want to be able to fire a second time after hitting so that the game isn't entirely based on luck.
* **Conversation:** 
    * The option should apply to the AI as well as the Player.
    * We should be able to fire again for each consecutive hit.
* **Confirmation:** 
    * The feature is handled in updateShot() method. The method returns when the player lands a shot, thus ending the method before the AI can fire. The AI firing is set in a do-while loop, finding new coordinates and firing again should a shot land.
    * 

-----

3. **Card:** As a Developer, I want Easy mode to be significantly easier so that players new to battleship or video games have the opportunity to understand the game in a relaxed environment.
* **Conversation:** 
    * Easy Mode should have a simple, inefficient pattern
    * Easy Mode should be slow enough for User to take their time with learning the game
* **Confirmation:** 
    * The feature is handled in getcomputerfirecoords(), where it chooses the computer fire coordinates based on difficulty. It iterates through the possible coordinates one at a time in a snake pattern so that the user can clearly see how much time they have until the computer starts to hit their ships.
    * 