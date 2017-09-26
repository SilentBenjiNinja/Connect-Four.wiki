# Backlog

**Goal Title** | **Description** | **Tasks**
-|-|-
Board | The playing field of the game. It has seven slots of six fields each. Every field can either be occupied by Player 1, by Player 2 or by neither. | **ArrayFieldValues** (*Array with one element for each field on the board*), **Chips** (Sprites for occupied fields), **UpdateArray** (*Function to visually update the array when a chip was dropped*)
Player Input | The player can either click a slot or move the slot selection left and right with the arrow keys and drop chips with the enter key. While the mouse is inside of the canvas, it overrides keyboard input. Two players take turns. | 
Dropping Chips | The chips are dropping into the slots with an animation and an effect when landing. When the chosen slot has no vacant field, it tells the player to try again. | **Dropping Animation** (*Sprites for dropping chips in motion*), **FallingLoop** (*Animation Loop for the dropping chips*), **UpdateArrayDelay** (*Wait for animation before visually updating*), **BlockPlayerInput** (*Disable player input while simulating*), **Landing Effect** (*Sprites for the landing effect*), **LandingAnimation** (*Play landing effect when finished Falling Loop*), **Try Again Message** (*Sprite*), **TryAgainMessage** (*Triggers Try Again Message on attempting to drop a chip into a fully occupied slot*)
Current Slot Arrow | The slot that the player is about to drop his chip into is visibly marked with an arrow. A preview of where the chip will be landing is displayed. On no vacancy a slot will be greyed out, has no arrow when hovered over and is skipped upon keyboard selection. | 
Player Turn Display | The players always get to know whose turn it is. When input is blocked, the display is not rendered. | 
Result Message | There is an effect that shows four chips of a kind connecting. The player who set the winning chip will be visually celebrated by the game. When the game ends in a tie, a corresponding message is displayed.
Menu | A simple menu with a start button, credits and some fancy visuals. | 
Singleplayer Mode / AI | A separate game mode where singleplayers can test their luck against an AI. | 