#Level Creation

Connecting Blocks uses the free, easy to use and flexible map editor [Tiled](http://www.mapeditor.org/) for levels.

To get started:

1. Download [Tiled](http://www.mapeditor.org/)
2. Download the [tiles.png](https://github.com/Zomis/Connecting-Blocks/tree/master/android/assets/levels) file to an empty directory on your computer.
3. In this directory, create a subdirectory with the name of your levelset. This will be your levelset directory.
4. Download some already existing [.tmx files](https://github.com/Zomis/Connecting-Blocks/tree/master/android/assets/levels/tutorial) and place them in your levelset directory.
5. Rename the tmx files you downloaded to `yourlevelsetname-x.tmx`, where `yourlevelsetname` is the name of your levelset directory and `x` is the level number for that level. Changing a level number is as easy as changing the file name.

So the directory structure will be like this:

    your_levels/
        tiles.png
        somelevelset/
            somelevelset-1.tmx
            somelevelset-2.tmx
            somelevelset-3.tmx
            ...

Now open the tmx files in tiled.

Inside tiled, enable the following options:
- View --> Show Grid
- View --> Snap to Grid

Now you're ready to go!

#Testing your maps

To test your maps on Android, create a directory named `connBlocks` (**case-sensetive!**) on your external storage. Inside it, create a directory named `levels`. Put your `somelevelset/` levelset directory there.

##Map Layers

There are three types of layers in the TMX files that is read by the game:

- Map Layout
- Connections
- Specials

##Map Objects

Connections and Specials are both object-layers. To create an object, you can use the *Insert Rectangle* and *Insert Polygon* tools. **No other shapes are currently supported**. When using polygons, make sure that they either cover a full square or don't cover the square at all, otherwise they will probably not be loaded by the game as you expect them to.

Each Map Object has *Custom Properties*. All objects inherits properties from their layer, but may override them. If neither the object or the layer specifies a property, its default value is used.

###Map Layout

To change the map layout, use the layer with the exact name 'map'.

In this layer, use the Stamp Brush, Bucket Fill, and Eraser as you like to create the map layout that you want. The four available tiles are, from left to right:

- Impassable wall: No connections can move here.
- Goal: When all Goal tiles has been filled, map is finished
- No-Goal: As long as there is a No-Goal tile that has a connection on it, map cannot be finished.
- Freezed: Prevents connections from connecting to other connections.

###Connections

All connections must be placed in a layer which name *begins* with `conn`.

For an introduction to Map Objects and Custom Properties, see "Map Objects" above.

The following properties can be used on connections:

- `connectGroups`: Indicates which colors the connection will connect to. This uses [Bitmasks](http://en.wikipedia.org/wiki/Mask_%28computing%29) written in decimal form. For example, 10011 in binary = 16+2+1 = 19 in decimal form, and indicates that it can connect to group 16, 2 (red) and 1 (blue). *Default: 1*
- `farAway`: 1 if the connection continues until it hits a wall, 0 otherwise. *Default: 0*
- `pusher`: 1 if the connection can push other connections, 0 otherwise. *Default: 0*
- `pushable`: 1 if the connection is pushable by other connections, 0 otherwise. *Default: 0*
- `controllable`: 1 if the connection is directly controllable by the player, 0 otherwise. *Default: 1*

###Specials

All specials must be placed in a layer which name *begins* with `spec`.

For an introduction to Map Objects and Custom Properties, see "Map Objects" above.

The following properties can be used on specials:

- `blockBreak`: Will destroy parts of a connection. Can be used to split a connection in two.
- `blockCreator`: Bumping into this will create a new block for the connection on this position.
- `blockLink`: Set the value of this to a number. It works as a teleporter, so blocks entering one `blockLink` will exit the other with the same number.
- `modifier`: Bumping into this will modify the layout of the connection
- `forward`: Entering this will continue to move the connection forward until it passes it or bumps into an obstacle.
- `denyDirections`: Set the value of this to a string indicating which directions are not allowed to enter this block from. The value "LR" for example will make it impossible to enter this tile from the left or right side.
- `usageCount`: Use this in combination with another property to limit the number of times it can be used. Does not yet work for `blockLink` and `noForward`
- `noForward`: Entering this will prevent the block from continuing in the same direction.
- `minSize` and `maxSize`: Specify integer values for these two to limit the size of connections entering them. A connection with size outside the specified range will not be able to move here.
- `requiredColor`: Set the value to a connectionGroups bitmask to require a connection to have the bitmask for it to move here. A connection that does not have the required colors may not enter.
- `deniedColor`: Set the value to a connectionGroups bitmask to prevent a connection having that bitmask to move here.
- `move`: When entered, forces the connection to move to a specific direction. Possible values: `L`, `R`, `U`, `D` (Left, Right, Up, Down)