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