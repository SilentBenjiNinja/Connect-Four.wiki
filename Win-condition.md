## The Code

    function checkWin(vx, vy) {
        var winCondFulfilled = false,
            maxLength = InitWinCondition,
            direction,
            dx,
            dy,
            i,
            counter,
            positiveCount,
            negativeCount,
            checkX,
            checkY;
        
        for (direction = 0; direction < 4; direction += 1) {
            counter = 1;
            positiveCount = true;
            negativeCount = true;
            
            switch (direction) {
                case 0:             //Horizontal
                    dx = 1;
                    dy = 0;
                    break;
                case 1:             //Positive diagonal
                    dx = 1;
                    dy = 1;
                    break;
                case 2:             //Negative diagonal
                    dx = 1;
                    dy = -1;
                    break;
                case 3:             //Vertical
                    dx = 0;
                    dy = 1;
                    break;
            }
        
            for (i = 1; i < maxLength; i += 1) {
                if (positiveCount) {
                    checkX = vx + i * dx;
                    checkY = vy + i * dy;
                    if (isIndexValid(checkX, 'x') && isIndexValid(checkY, 'y') && ArrayFieldValues[checkX][checkY] === PlayerTurn) {
                        counter += 1;
                    } else {
                        positiveCount = false;
                    }
                }
                if (negativeCount) {
                    checkX = vx - i * dx;
                    checkY = vy - i * dy;
                    if (isIndexValid(checkX, 'x') && isIndexValid(checkY, 'y') && ArrayFieldValues[checkX][checkY] === PlayerTurn) {
                        counter += 1;
                    } else {
                        negativeCount = false;
                    }
                }
            }
        
            if (counter >= maxLength) {
                winCondFulfilled = true;
                break;
            }
        }
        return winCondFulfilled;
    }

---

## // What it does

The outer for loop handles the four directions horizontal, diagonalplus (from upperleft), diagonalminus (from lowerleft) and vertical in this order. A switch sets the dx and dy variables (for direction x and y) for every iteration. For every direction, the inner for loop checks positive and negative fields from the start field for chips of the same color as the most recently dropped (PlayerTurn), but only if the given index is in bounds of the board array. For every iteration of the inner loop it checks one field further away from the initial field, alternating between positive and negative until both sides are checked.