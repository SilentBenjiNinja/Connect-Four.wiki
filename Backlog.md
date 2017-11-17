**Goal Title** | **Description** | **Tasks** | **Status**
-|-|-|-
Board | The playing field of the game. It has seven slots of six fields each. Every field can either be occupied by Player 1, by Player 2 or by neither. | **ArrayFieldValues** (*Array with one element for each field on the board*) | Done
||| **Chips** (Sprites for occupied fields) | Done
||| **UpdateBoard** (*Updating the visual depiction of the array when a chip has landed*) | Done
Player Input | The player can click a slot with the mouse to drop a chip. | **SelectionInput** (*Index of currently selected slot*) | Done
||| **IsMouseInsideCanvas** (*Returns true if the mouse pointer is between the canvas' x and y values*) | Done
||| **MouseToSelection** (*Return index of the slot by given mouse position while IsMouseInsideCanvas equals true*) | Done
||| **DropChip** (*Drops a chip into slot of index SelectionInput when the mouse is clicked while IsMouseInsideCanvas*) | Done
Dropping Chips | The chips are dropping into the slots with an animation and an effect when landing. When the chosen slot has no vacant field, it tells the player to try again. | **Dropping Animation** (*Sprites for dropping chips in motion*) | Done
||| **FallingLoop** (*Animation Loop for the dropping chips*) | Done
||| **UpdateArrayDelay** (*Waiting for animation before visually updating*) | Done
||| **BlockPlayerInput** (*Disable player input while simulating, enable afterwards*) | Done
||| **Landing Effect** (*Sprites for the landing effect*) | Done
||| **LandingAnimation** (*Play landing effect when finished Falling Loop*) | Done
||| **Try Again Message** (*Sprite*) | Done
||| **IsSlotOccupied** (*Returns true if ArraySlotVacancy returns 0 from the index parameter*) | Done
||| **TryAgainMessage** (*Trigger Try Again Message on attempting to drop a chip where IsSlotOccupied*) | Done
Keyboard Input & Current Slot Feedback | The slot selection is visibly marked with an arrow. A preview of where the chip will be landing is displayed. The player can also move the slot selection to the left and the right with the arrow keys and drop chips with the enter key. While the mouse is inside of the canvas, it overrides keyboard input. On no vacancy a slot has no arrow when hovered over. This slot will also be skipped by keyboard selection. | **Selection Arrow** (*Sprite for the arrow above the selected slot*) | Done
||| **UpdateSelectionArrow** (*Updating the visual feedback of SelectionInput*) | Done
||| **Preview Chip** (*Sprite for the preview*) | Done
||| **UpdateChipPreview** (*Updating the visual feedback, rendering a chip at position SelectionInput for x and correspondingly ArraySlotVacancy-1 for y*) | Done
||| **Input Effect** (*Sprites for the player input effect*) | Done
||| **InputEffect** (*Trigger Input Effect when called in DropChip*) | Done
||| **KeyboardToSelection** (*Returning new slot index from left/right keyboard input while IsMouseInsideCanvas is false*) | Done
||| **DropChip+** (*DropChip can now also be triggered by the Enter key*) | Done
||| **MouseToSelection+** (*MouseToSelection can now also give back -1 if IsSlotOccupied*) | Done
Player Turns | Two players take turns. They always get to know whose turn it is by a turn display. When input is blocked, the display is not rendered. | **NextPlayersTurn** (*Setting the next player to take turns, according to the current player*) | Done
||| **Turn Display** (*Sprites for player turn messages*) | Done
||| **RenderTurnDisplay** (*Shows or hides turn display from BlockPlayerInput*) | Done
Result Message | There is an effect that shows four chips of a kind connecting. The player who set the winning chip will be visually celebrated by the game. When the game ends in a tie, a corresponding message is displayed. A replay button is offered. | **CheckWin** (*After player turns, check for win condition, return boolean*) | Done
||| **CheckTie** (*If checkWin is false, check for each slot if occupied, return true if every slot is occupied*) | Done
||| **Win Effect** (*Sprites for winning effect*) | Done
||| **Winner Celebration** (*Sprites for winner celebration (fireworks?)*) | Done
||| **ResultMessage** (*Takes the winner index or 0 for tie and gives back the result message*) | Done
||| **Replay Button** (*Sprite for the replay button*) | Done
||| **GameEnd** (*Called when checkWin or checkTie is true, blocks further player input and triggers result message, replay button and player celebration*) | Done
Modular Pattern / Typescript architecture | Rewriting the script for a modular architecture | Researching TypeScript, NPM & Node.js | **DOING**
||| Mapping class structure | **PENDING**
||| Implementation | **PENDING**
Menu | A simple menu with a start button, credits and some fancy visuals. | **Buttons** (*Sprites for Start, How to Play, About, Credits*) | *low prio*
||| **Background** (*Sprites for the background*) | *low prio*
||| **MenuState** (*0 = Menu, 1 = Game, 2 = How to play, 3 = About, 4 = Credits*) | *low prio*
Singleplayer Mode (vs. AI) / Online Multiplayer | Separate game modes where singleplayers can test their luck against an AI or players around the world. || *low prio*