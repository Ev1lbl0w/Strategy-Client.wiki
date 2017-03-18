Terrain in "Strategy" is randomly generated, but all of them have:

- 3 [trees](Tree)
- 4 [holes](Hole)
- 4 [rocks](Rock)
- 2 [lakes](Lake)
- 29 [empty grass fields](Grass)

Terrain plays an important role in the game. Different types of terrain offer different advantages and disadvantages. For example, Trees are useful for Snipers, since they can climb them and hit everyone. Holes and Stones protect units from frontal attacks. Lakes heal units, and etc...

For more info on what each terrain does, click the links above to find out more.

### Generation algorithm

The algorithm used to generate the terrain is rather rudimentary. Before, I simply tested if an empty grass field was connected to another one. It looked good, but a week later, it revealed me a fatal flaw. The algorithm simply tested if a "grass" was connected to another "grass". So, he would make this board, for example, valid:

Suppose a green square is just grass, and a gray square is a stone/obstacle:

![Test Case](http://image.prntscr.com/image/46187ac95131487fba264d33ef1bbba8.png)

If you look at the grass field surrounded by the red rectangle, you can see they're connected to each other. However, there is no way for a unit to access those fields. (And no, unit's can't walk on diagonal).

This forced me to enhance the algorithm to detect this kind of situations. And what I came up with was a "grouping" algorithm (something of the sort).

How does it work? Well, it basically checks how many groups of connected and isolated "grasses" there are on a map. If there's more than 1 group, it means one of them is inaccessible and the terrain must be generated again.

Here's an image to clarify.

![Groups](https://jme-hub-cdn-jmonkeyengineor.netdna-ssl.com/uploads/default/original/2X/5/5423b14c88fff0f521c569bab8c1c8544f87173c.png)

So far it worked flawlessly. It's not the most efficient algorithm (see the *benchmark* section), but for the purpose of the game, it works fast enough.

### Benchmark

To ensure the algorithm was fast enough to be used in the game (at minimum taking less that 5 seconds to generate), I decided to benchmark this algorithm. I made the game generate 5000 boards and then show some useful info.

Here's the debug output:

`Benchmarking board algorithm...`  
`Benchmark complete`  
`------------------`  

`Number of boards                    : 5000`  
`Number attempts                     : 81680`  
`Average attempts per board          : 16.34`  

`Number of millis                    : 163118ms (163.11801)s`  
`Number of millis per board (average): 32.6236ms (0.032623604)s`  

Looking at the _average attempts per board_ number shows that this algorithm is not very efficient. The computer needs to create in average 16 boards per 1 board valid. However, the time it takes to create a valid board is only 32ms, which is, for me, extremely good.

This benchmark test was made on the computer I'm using to develop the game, and it's a low-end PC. The CPU is an _Intel Core i3 330M_ clocked at _2.13 GHz_. On better computers, I suppose it runs even faster. If you wish to do the test yourself, press **B** in-game to start the test. Note that you need to have run the game by the console to see the output and that the game's window will be frozen while the test is running.