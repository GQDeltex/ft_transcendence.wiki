All of this is WorkInProgress

the game for now will consist of only 2 players;
each player will control their "paddle" and broadcast any change in direction to the other player in order to see both each

the ball itself for now will bounce probably randomly, although an angle change based on collision would also be plausible

the entire game needs to be started by the players at the same time in order for the moves to connect
  therefore they need to ping each other to find out current connection speed (on repeated pings we might implement this to slow down the game with increasing delay)

the game itself will either only render frames if possible (better use). the alternative is to set a FpS value although frames may overlap and (i don't know what happens then yet)

the game and all its contents have to be calculated in regards to the clients window width in order to allow gameplay from any device
Alternatively we could set a fixed gamesize and rely on pixelvalues for calculations but the basics for the independent coordinates are close to done