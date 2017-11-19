Response Structures
-------------------------------
* [`gameInit`](#gameInit)  

## gameInit
```javascript
    {
        "event": "gameInit",
        "data": {
            playerPositions: [(x1, y1),(x2, y2)], //Player1 and Player2 positions
            obstaclePositions: [(x,y),...] //List of tuples (x,y)
        }
    }
```