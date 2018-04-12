Initially, there is a Robot at position (0, 0). Given a sequence of its moves, judge if this robot makes a circle, which means it moves back to the original place.

The move sequence is represented by a string. And each move is represent by a character. The valid robot moves are R (Right), L (Left), U (Up) and D (down). The output should be true or false representing whether the robot makes a circle.

```js
/**
 * @param {string} moves
 * @return {boolean}
 */
var judgeCircle = function(moves) {
    const currentSpot = {
        x: 0,
        y: 0,
    }
    let moveCount = 0 ;
    const totalLength = moves.length;
    while(moveCount<totalLength){
        const s = moves.slice(moveCount, (moveCount +1 ));
        switch (s){
            case 'L':{
                currentSpot.x = currentSpot.x-1;
                break;
            }
            case 'R':{
                 currentSpot.x = currentSpot.x+1;
                break;
            }
            case 'U':{
                 currentSpot.y = currentSpot.y+1;
                break;
            }
            case 'D':{
                 currentSpot.y = currentSpot.y-1;
                break;
            }
            default:{
                break;
            }
        }
        moveCount++;
    }
    if(currentSpot.x == 0 && currentSpot.y == 0){
        return true;
    }
    return false;
};
```