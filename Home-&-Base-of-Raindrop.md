# Welcome to the Raindrop wiki!

Main ideas:

## Dynamic Properties as base of storage.

Dynamic properties allow to seamlessly interact with data from many different sources, so they were picked as a base for Raindrop Engine.

## Display: base of Engine.

Displays in Raindrop are made using particles. That causes lag but it allows to show ANY color in RGBA format and allows to make small screens with normal resolution.
Display data is saved using a 3D RGBA Array.

## Drops

Any moveable object on Display is called a **Drop**. Currently there are 2 type of drops: 1x1 pixel drop and rectangular drop with any sizes. Drops are first drawn on layers of the Display and then "converted" to moveable objects. Drops can currently move, teleport and check for collision with other layers, 1x1 pixel Drop can change it's color.
I'd recommend not to define more than 1 Drop on 1 layer because of their overlapping may cause problems.