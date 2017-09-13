Welcome to the Pill Dropper wiki!

## Vision Statement

'Pill Dropper' is a Dr. Mario inspired puzzle game for singleplayers. It is written in HTML/JavaScript with use of the Pixi.js library. The player's task is to strategically clean the board from pest blocks by connecting them with equally colored pill blocks in rows of four.

---

## Gameplay

The gameplay of 'Pill Dropper' resembles that of Dr. Mario. The player has to strategically place blocks in a manner similar to Tetris, but with a few differences:

* the board is initially filled with singular blocks (pests) that the player has to remove
* the dropping blocks (pills) are always two by one block in size
* all blocks are color coded and require equally colored blocks adjacent to them
* only four blocks in a row are required
* the blocks may connect horizontally *as well as vertically*

**Links:**
- *Dr. Mario Online (GB Version)*: https://www.playr.org/play/dr._mario/157

**Analysis: Game Loops**

1. The player rotates and moves the pill.
2. The player positions the pill on the playing field.
3. The player connects four or more blocks of a color.
4. The player makes falling blocks connect for a combo.
5. The player clears the board from the pests.