## The Code

`function checkWin(vX, vY) {`

`var winCondFulfilled = false;`

`var maxLength = 4;`

`for (d = 0; d < 4; d += 1) {`

`switch(d)`

`case(0) horiz dX = 1; dY = 0`

`case(1) dgpls dX = 1; dY = 1`

`case(2) dgmin dX = 1; dY = -1`

`case(3) verti dX = 0; dY = 1`

`counter = 1;`

`plus = true;`

`minus = true;`

`for i=1; i<maxLength; i++`

`if plus`

`if AFV[vX + i*dX][vY + i*dY] === playerTurn`

`counter + 1;`

`else`

`plus = false;`

`if minus`

`if AFV[vX - i*dX][vY - i*dY] === playerTurn`

`counter + 1;`

`else`

`minus = false;`

`if counter >= maxLength`

`}`

`return winCondFulfilled;`

`}`

---

## // What it does

Check in all 4 directions: horizontal, vertical, diagonalplus (from upperleft), diagonalminus (from lowerleft)
begin horizontal and continue with diagonals plus then minus, finally vertical
count up both sides alternately until they make dead ends or a win condition
set winCondFulfilled to true if last happens