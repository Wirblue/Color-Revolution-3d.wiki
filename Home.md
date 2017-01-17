**Welcome to the Color Revolution 3d wiki!**

## Usage

./Color_Revolution_3d [Map]
_(see map section for more information)_

## Maps

The map must be a square with carac "0, 1, 2, 3, 4, 5, 6, 7, 8, 9, p"

* 0 -> Empty place
* 1, 2, 3, 4, 5, 6, 7, 9 -> different type of wall (use the texture)
* 8 -> a bloc u can move (with pose touch)
* p -> player start pos (the number of 'p' define the number of players)


Map example :                                                                                
* 111111
* 1p1004
* 3030p5
* 100006
* 111111

## Texture (/texture/wall$)

Textures files are 10x10 square compose with number between 0 and 9.
Higher is the number, lower is the luminosity.

## Color (/texture/color)

Each line match with one of the 9 colors with this format :
[red][green][blue]