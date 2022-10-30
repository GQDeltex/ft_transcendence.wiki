# The Game

## Overview

The Pong Game is a very basic game, where two players try to score points by directing the "Ball" behind the others "Paddle", whilst defending their own side of the Game. Points are Tallied up in two on screen counters, one per player. Besides that the last visual element is a dotted vertical line through the center of the playing field.  
Though one might remember two horizontal bars at the top and bottom of the Game that represent the walls where the Ball reflects back into the Game, but those Elements were not part of the original version from 1972, but can be found since the game was implemented to other devices around 1976

## Running the Game

Upon being on the "Play" Page one is being set into a Queue of players waiting to Match with the next entering Player to start a Game of Pong,
which shortly after finding a Match starts.
Each player sees the game from the point of view where ones self (Paddle,User,Score) is located on the right of the screen.
the Paddle is controlled with the arrow keys.
the Game ends when one Player reaches a Score of 10

## Our Version

In our Implementation of the Game, it is being rendered and calculated on the Browser of each User, where they each come up with in what direction the ball will reflect after being intercepted by their Paddle.
when one User completes this calculation, it updates its own display and sends an updated Position and Direction of the Ball to the Opponent, who then refreshes the rendering of the game on his side.
the same procedure goes when transmitting Direction changes in the Paddle.

This way only traffic on the Server is when Positions or Directions change, whereas in other implementations the position is updated very frequently, making the game less efficient.
Because we render ones own side and make that sides calculation on the User side, the cations of the Opponent may be delayed, for those have to route through the server in order to be displayed.

another way of implementing the Game would be to have it run completely on the server (instead of running on each User) while taking in inputs from the users, leading to all movements to be equally influenced by connection-speeds (Lag)

