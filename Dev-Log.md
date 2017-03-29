Mar 9 2017 

# Game.html 
- Used the base code, with a single ball that moves smoothly with arrow keys (purple ball) 

- Added bouncing to ball by reversing the velocity when making contact with the canvas borders.

- Changed canvas size from 300 x 300 to 650 X 650 px, to make the game more spacious, increased ball speed to compensate for extra distance 

- Added a second ball (orange) that is controlled with the WASD keys, making the game multiplayer. 

- Balls were moving too fast, difficult to control. Added brakes for both players, used by pressing alt for arrow keys and shift for WASD. 

- Added StreetFighter 2 music to the game, (Guile's theme) 

- Changed the balls to the shrim images (Shrimad and Shrim-Very-Mad) 

- Added 10 golden blocks (coins) to randomly spawn onto the canvas with space between them, no collision yet.

- Added collision, the score goes up by 1 after each collision by a player, but the coins do not disappear

- Fixed the bug, the coins now disappear and 2 scores were made, one for each player. In addition the scores do not flicker anymore 

- Added a win page, after score = 100 for any player, the win page will draw the name of the character that won while congratulating the winner. 

# Load.html 
- A loading page was added, animation of bar loading from 1 - 100% (looks classy)

- Bug Fixing, the load bar smoothly transitions to the game 

- Added a cool background to the loading animation 

- added a button to connect the load page to the game.html

# Index.html
- This is the title page 

- Added a button that connects the title page to the actual game.html

- Used CSS to stylize the button and the title, added a cool background

- Changed the button path to go to the loading page, then the game page 


