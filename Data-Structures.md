Client API Response Structures
-------------------------------
* [`gameInit`](#gameInit)  

## gameInit
```javascript
{
    "event": "gameInit",
    "data": {
        "boardSize": {
            "width": x, //int
            "height": y //int
        }
        "playerPositions": [[x1, y1],[x2, y2]], //Player1 and Player2 positions
        "obstaclePositions": [[x,y],..., [xn, yn]] //List of tuples [x,y], where x and y represents the corresponding coordinates for the position of the obstacle.
    }
}
```

Session Object Structure
-------------------------

```javascript
{
    "learning_engine": <LearningEngine Object>,
    "game_meta": {
        "player_pos": [ (player1_x, player1_y), (player2_x, player2_y) ],
        "obstacles": [ (x1, y1), ... (xn, yn) ], // List of tuples (x,y) representing the coordinates of the obstacles on the game grid. n can be a maximum of sqrt(grid_width*grid_height)
         "grid_height": Int,
         "grid_width": Int
     },
     "action": String, //string representing user's latest move (can be 'up', 'down', 'left', or 'right)
     "turn": Int //represents if user/opponent assumes player 1 or player 2 role (can be 1 or 2)
}
```