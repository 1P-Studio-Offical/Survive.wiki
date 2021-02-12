# Welcome to Rules of the game Page!
## This page will show you the rules behind the operations
### 1.Moving
### 1.移动
### Just like what we said in "Command" Page,when the player moves left or right,it will "jump" onto the block if it can.
### The logic behind the moving is a bit like this:
### if(can go through the block on the direction)
### go forward in the direction
### but when the player moves left or right:
### if(can't go through the block in the direction)
### check if(can go thtough the block above the player And can go through the block above the block that blocks the player)
### then let(player goes onto the block in the way)
### Here's some images that taken in version 1.3.4,the latest and most stable version about moving logic
### The origin position of player: x = 128,y = 64
![Player at (128,64)](file:///C:/Users/hp/Pictures/Wiki_Rules_En_1.png)