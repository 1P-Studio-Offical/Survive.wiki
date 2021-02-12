# Welcome to Rules of the game Page!
## This page will show you the rules behind the operations
### 1.Moving
### 1.移动
### Just like what we said in "Command" Page,when the player moves left or right,it will "jump" onto the block if it can.
### 正如我们在"Command"页面所说，当玩家左移或右移时，它会跳上方块，如果可以的话。
### The logic behind the moving is a bit like this:
### if(can go through the block on the direction)
### go forward in the direction
### 如果(能穿过移动方向上的方块)
### 在对应方向上前进一格
### but when the player moves left or right:
### if(can't go through the block in the direction)
### check if(can go thtough the block above the player And can go through the block above the block that blocks the player)
### then let(player goes onto the block in the way)
### Here's some images that taken in version 1.3.4,the latest and most stable version about moving logic
### The origin position of player: x = 128,y = 64
