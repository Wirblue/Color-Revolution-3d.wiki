**Welcome to the Color Revolution 3d wiki!**

This project is realize with the csfml library.

## Usage

./Color_Revolution_3d [Map]

The projet use the csfml library.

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

Each line match with one of the 9 colors use the RGB code :
[red - 000][green - 000][blue - 000]

## Macro

If u want more option you can modifie the macro of the file "/include/w3d.h".
_(a config file will be add soon, I do not advise you to change the uncited MACRO)_

* WIDTH -> width of the window
* HEIGHT -> height of the window
* PRECISION -> precision of the raycast
* SPEED -> move speed
* ROTATE -> angle for the rotation
* CROSS_HAIR -> size of the cross_hair
* OMBRAGE -> color a the corner wall
* R_DIST -> render distance
* TAILLE_MUR -> size of the walls
* MINIM_X && MINIM_Y -> coordinate of the minimap
* MINIM_SIZE -> size of the minimap