You can add your own custom rooms to the pool for generation in your games in two complicated steps:  
 - creating the .nbt structure file(s)
 - implementing the structure(s) into the data pack

Please read this entire page before attempting to begin!

### Prerequisite Knowledge

You should know the basic mechanics of jigsaw blocks, .nbt structure files, and template pools.  
Paths branching out of the hub use jigsaw blocks to generate properly.  
Path structures generate blueprint structures.  
Blueprint structures generate either room structures or smaller blueprint structures.  
Room structures are filled with tiny decoration structures.  


### Creating a new Room Structure

When designing a new room, ther are some vertical and horizontal rules you must follow.  

Horizontal Restrictions:  
 - The width and depth of all rooms must be a multiple of 5.  
   This means that all rooms can be divided up into squares of 5x5 blocks.  
 - The max room size is 9x9 squares (45x45 blocks) though I don't recommend it.  
 - Doorframes leading out of a room must be centered on these squares in order to connect properly.  

Verticle Restrictions:  
 - You can build down to 6 blocks below ground level and 13 blocks above ground level.  
 - A room can be up to three floors tall.  
 - Each floor has 4 blocks in-between ground levels.  
   This means that the max height a room can be is 30 blocks tall (6+1+4+1+4+1+13) as long as all door frames are on the appropreate height(s).


#### Naming Guidelines

All room structures are named to be saved and organized by size first, then doorframe position(s), and lastly unique feature.  
It is strongly recommended you follow these guidelines in your structure block:  

Structure Name: ```rsot:rooms/<horizontal_square_dimensions>/<doorframe_positions>_<unique_feature>```
 - horizontal_square_dimensions: always in the form of ```#x#``` with the smaller number first.  eg. ```3x4``` would represent a room 12x16 blocks thicc.  
 - doorframe_positions: list of ```<edge><possible_floors>``` separated by ```_``` underscores.  Listed in order of smallest edge number to largest edge number.
   - edge: square edge number of structure, starting from one of the structure corners and increasing clockwise from a bird's eye view.  Typically, the starting edge is after the red line of the structure bounding box because I built all these structures in one world arrayed all next to each other.  
![count edges like this](https://github.com/CrownedComedian/Red-Sands-of-Time-Data-Pack/blob/main/Red%20Sands%20of%20Time/images/edges_example.png?raw=true)  
   - possible_floors: combination of ```b``` ```m``` ```t```.
     - ```b```: represents a doorframe that could generate on the bottom floor.   
     - ```m```: represents a doorframe that could generate on the middle floor.  
     - ```t```: represents a doorframe that could generate on the top floor.  

Examples:

```rsot:rooms/2x5/4bmt_11bmt_empty_flower_pots```: Let's break it down!  
 - ```2x5```: this tells me that the room is 10x25 blocks wide.  
 - ```4bmt_11bmt```: this tells me that there are two doorframes leading out of this room, one on edge 4 and the other on edge 11.  Edges 4 and 11 are symmetric opposites of each other because of the 2x5 perimeter.  Since both doorframes share the same ```bmt``` suffix, they are both on the same level.  Each doorframe can be placed on either the bottom, middle, or top floors, meaning the structure's height never exceeds the 13 block limit above both doorframe's ground level nor does the structure decend more than 6 blocks below the ground level.  This structure is only one floor tall, and at max 20 blocks tall.  
 - ```empty_flower_pots``` the prominent feature that I think of when I see this room.  Just something I can remeber it by.  

```rsot:rooms/3x3/2t_5m_8b_spire```: This one is a classic!
 - ```3x3```: this is 15x15 blocks wide.  
 - ```2t_5m_8b```: there are three doorframes leading out of this room. Because this is a 3x3 perimeter and we start counting edges from a corner of the structure, we can deduce that each doorframe is in the center of a side of the structure.  Three of the structure sides have doorframes, while one side does not.  Each doorframe is on a different level because each hold a unique suffix.  The doorframe on edge 2 can only be placed on the top floor.  The doorframe on edge 5 can only be placed on the middle floor.  The doorframe on edge 8 can only be placed on the bottom floor.  
 - ```spire``` the spiral staircase where players have to jump from one level to the next.  Seen all the time in SoT.  


#### Block Palette

Because players are in adventure mode, we must specify which blocks we allow them to place torches/carpet on.  
This list can be found in ```data/rsot/tags/block/carpet_placeable.json```.  
Torches use the ```placeable``` list which includes the ```carpet_placable``` list and Minecraft's ```wool_carpets``` list.  
This is done so players cannot place more carpet on top of carpet, while allowing torches to be placed even when targeting the side of a carpet block.  
Add any blocks you plan to use and want players to be able to place torches/carpet on to the ```carpet_placeable``` list.  

#### Structure Void

All structure void blocks will be replaced with the path decoration block.  

#### Decoration Jigsaw Blocks

I use jigsaw blocks to add decoration such as lapis, spawners, decorated pots, red sand, and candles.  
Place a jigsaw block 1 block above ground level, pointing up.  
Make sure the block above this jigsaw block is air.  
Fill in these fields as follows:  

Target Pool: ```rsot:decorations/<template_pool>```  
 - template_pool: should be ```potential_lapis_pile```, ```lapis_pile```, ```potential_interest```, ```interest```, ```potential_spawner```, ```spawner```, ```potential_candles```, ```candles```, or ```large_lapis_pile```.  

Name: ```minecraft:empty``` (defualt)  

Target Name: ```rsot:decoration```  

Turns into: ```minecraft:air``` (default)  

#### Door frame Jigsaw Blocks

Follow these jigsaw block configurations in order to connect rooms properly:  

Target Pool: ```minecraft:empty``` (default)  

Name: ```rsot:piece.<floor>.<square_depth>d.<square_length><side>```  
 - floor: one of ```b```, ```m```, or ```t```.  
   - ```b```: represents a doorframe that could generate on the bottom floor.  This requires the jigsaw block to be 1 block above ground level. 
   - ```m```: represents a doorframe that could generate on the middle floor.  This requires the jigsaw block to be 2 blocks above ground level. 
   - ```t```: represents a doorframe that could generate on the top floor.  This requires the jigsaw block to be 3 blocks above ground level.  
 - square_depth: how many squares deep does this room structure expand from this doorframe.  
 - square_length: how many squares in from the side edge of the room structure to this doorframe.  
 - side: either ```l```, or ```r```.  
   - ```l``` representing left.  This requires the jigsaw block to be 1 block left of the center of the doorframe's square.   
   - ```r``` representing right.  This requires the jigsaw block to be 1 block right of the center of the doorframe's square.   

Target Name: ```minecraft:empty``` (default)  

Turns into: ```minecraft:air``` (default)  

#### Deadend Structures

TODO - more on this to come at a later date


### Implementing With the Data Pack

TODO - more on this to come at a later date


### Creating a new Blueprint Structure

TODO - more on this to come at a later date