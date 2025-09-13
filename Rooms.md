Each Room has a specific number of Doors in a specific arrangement, as well as a given number of notes and/or items that will be randomly generated once the Player starts the game. \
Each room also has a predefined pool of furniture that can be found within. Furniture is also generated randomly at the start of each game \
and is used to interact with, potentially using an item in order to finding an item or note.

## Room Generation
The Layout of each house will be generated semi-randomly at the start of a game, including the room position and rotation, \
and which items/notes can be found within each room. \
Which items/notes **can** be found in what room is predetermined, but the actually generated items/notes are determined randomly.

## Door-Arrangements
The Doors can be arranged in the following ways: \
- Dead-End (1 Door)
- Corner (2 Doors)
- Straight (2 Doors) 
- T-Junction (3 Doors)
- Cross-Junction (4 Doors)

The rooms can be rotated in any way, so each wall of a room can potentially have a door.

TODO: Add Furniture to each room

## Room List

**Cellar** \
Shape: Dead-End \
Items: 1-2 \
Notes: 0

Item-Pool:
- Key
- Backpack
- Flashlight
- Crowbar

**Kitchen** \
Shape: T-Shaped \
Items: 0-1 \
Notes: 0

Item-Pool:
- Knife
- Flashlight

**Attic** \
Shape: Dead-End \
Items: 1-3 \
Notes: 0-1

Item-Pool:
- Flashlight
- Crowbar
- Backpack
- Lock pick set

Note-Pool:


**Bathroom** \
Shape: Dead-End \
Items: 0-1 \
Notes: 1-3

Item-Pool:
- Key

Note-Pool:

**Bedroom** \
Shape: Corner \
Items: 0-1 \
Notes: 1

Item-Pool:
- Key
- Backpack
- Flashlight

Note-Pool:

**Office** \
Shape: Corner \
Items: 0 \
Notes: 1

Note-Pool:
- 

**Front Yard (Starting Room)** \
Shape: Dead-End \
Items: 0 \
Notes: 0

**Dining Room** \
Shape: Straight \
Items: 0 \
Notes: 1-2

Note-Pool:
- 

**Basement** \
Shape: Dead-End  \
Items: 1-2 \
Notes: 0

Item-Pool:
- Crowbar
- Flashlight
- Key
- Backpack
- Knife

**Living Room** \
Shape: T-Shaped \
Items: 1 \
Notes: 0-1

Item-Pool:
- Key
- Knife
- Lock Pick Set

Note-Pool:
