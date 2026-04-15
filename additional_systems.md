# Designing Sailing Ships

Specifically for pirate themed games, this can be a useful system to design sailing ships and derive their properties from that design.
A ship consists of three diferent elements, **foundations**, **rooms**, and **masts**.
They will be drawn on sqared paper and represent a 2D ship.

Start by laying out **foundation** elements in a line as the top deck of the ship. Foundations define the length of your ship.

Under the deck you can attach **rooms**. To place a room, it needs three foundations or other rooms on the layer over it.
So the design will grow from the foundation layer downwards in a triangular shape. Rooms can also be placed on top of a foundation element.
Rooms can then be used as in the above examples.

Lastly add **masts** on top of the foundation. Starting with the first foundation element every second foundation can have a mast.
Every mast can be as many elements high, as there are room and foundation elements under it.
The first mast can be displayed as front facing instead of going straight up.
Masts and their attached sails generate the force to move the ship.

The result might look like this:

```
  |
# |    /
- - - -
  # #
```

To derive the attributes of the ship, we can calculate:

 - **Mass** is the sum of all used elements, each mast and foundation element having a mass of 1 and each room having a mass of 4
 - **Acceleration** is the fraction of the applied force divided by the mass of the moving object. Each used mast element generates 1 force.
 - **Speed** interestingly longer ships can move faster as the water moves more efficiently around longer hulls. The maximum speed is the acceleration times the length, which is the amount of foundation elements.


# Magic Abilities (Part of Special Abilites)

Casting magic is one of the most fascinating special abilities.
Leveling it up can give you additional spell points and access to higher level spells.
You can find extensive lists of spells in other sources.

An alternative approach is to choose an individual spell, and leveling up makes this spell stronger.
Your fireball would make more damage, you could teleport over a longer distance, or anything you can think of.
A destructive spell could be treated like a weapon of the same level, see below.
