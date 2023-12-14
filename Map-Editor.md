# Map Editor

If you run the game with the `editor` command-line parameter (`Link's Awakening DX HD.exe editor`) the in-game map editor will be enabled. If you run the game from Visual Studio, this flag should be applied automatically in this fork.

To access the map editor, enter the game world and press `Escape`. You should get a screen similar to this:

![image](https://github.com/ihm-tswow/Links-Awakening-DX-HD/assets/76849026/e291ba9e-d263-42fe-bd65-474103b04e0d)

On this screen, you can hover your mouse over any tile in the map, and if you press `Escape` again you will be instantly teleported to that location.

## Warning

Currently, it is _very_ easy to brick the game by removing the wrong thing or spawning some boss monsters, so make sure to frequently commit changes to your `Data` directory where map files are stored. A common symptom that something has gone wrong is randomly getting photo events the second you step into the overworld.

## Saving

Saving changes is done with the `Save...` button near the top-left of the screen. Changes made to _Tiles_ update immediately, while changes made to _Objects_ require you to exit / enter the map again to apply.

## Tile Editor

This one is used to edit the basic terrain. You add tiles by left-clicking them and remove them by right-clicking. To bring up a palette and select a tile, press and hold the `Ctrl` key.

![image](https://github.com/ihm-tswow/Links-Awakening-DX-HD/assets/76849026/1a821e3c-856a-4cab-add7-c654515e94e6)

## Object Editor

Edits map objects like enemies, trees, triggers, doors and so on. If you've ever used a 2D map editor before these are mostly familiar, and you can use the existing game as a reference for how individual objects work.

### Draw

Used the same way as the tile editor, left-clicking will place an object and right-clicking will remove it. To bring up a palette and select an object, press and hold the `Ctrl` key.

![image](https://github.com/ihm-tswow/Links-Awakening-DX-HD/assets/76849026/e77541c3-7098-41e7-8e1e-563a821de81b)

### Edit

This mode allows you to select individual objects on the map and move them or edit their properties, such as what rooms a door should lead to or what song a music object should play. The properties show up on the right side of the screen when you select an object.

![image](https://github.com/ihm-tswow/Links-Awakening-DX-HD/assets/76849026/ef0fe81d-8ece-4554-a620-1ec3c01dd62a)

