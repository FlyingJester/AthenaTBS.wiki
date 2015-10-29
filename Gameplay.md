Gameplay of Athena
==================

Play alternates turns between two or more players. On your turn, you may issue commands to your units. There are three general types of units: normal units, builders, and buildings. All units fall into one of these categories.

Commands for Normal Units
-------------------------

An ordinary unit has at least two possible actions: movement and attacking. After an attack, the unit may not perform any more actions until the end of the turn. Movement may only be performed once per turn.

Commands for Builders
---------------------

Builders have all the same actions as normal units, plus a build action. After building, no more actions can be performed that turn.

Commands for Buildings
----------------------

Buildings may or may not have a build unit action. This action constructs a new unit, and can only be performed once per turn.

Movement
========

Units that are not buildings may move once per turn. A unit is limited in its movement by the terrain around it, where other units are (you may not move through or on top of another unit), and where buildings are (you may not move through or on top of a building, except for the path building).

Different kinds of tiles have different movement costs. For instance, you can not move as far over swamp or hills as you can over a field.

There are certain buildings, such as bridges and roads, that allow a unit to move over an otherwise impassible tile, or may change its movement cost.

Attacking
=========

Most units have an attack command, although on some units (such as builders) it may not be very effective.

After attacking, the unit may not perform any other actions that turn. For instance, you may move and then attack using the same unit, but you may not attack and then move the same unit.

Attacking causes damage that lowers an enemy units HP. When a unit's HP reaches zero, it is destroyed (TODO: This currently takes until the end of the turn. Is this an actual mechanic, or an accidental effect?).

Building
========

There two main kinds of buildings: paths, and not paths. While they are both buildings, they behave somewhat differently.

Normal Buildings
----------------
(as opposed to paths)

Normal buildings may only be placed next to a path, and only on a tile that can be walked on, where no other unit except the builder is standing. You may build as many buildings as you want, but the number of buildings is limited by how many spaces there are next to path tiles.

Paths
-----

Paths are different than normal buildings in two important ways: you may only place a limited number of paths (TODO: dependent on the size of the map?), and you may place them on any tile where this is not already a building.

Winning the Game
================

The normal goal of the game is to be the only player with any non-building units on the field. This is normally accomplished by attacking and destroying all enemy units.

(TODO: Explain the other game modes, and explain how unit-constructing buildings fit in.)
