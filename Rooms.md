Each Room has a specific number of Doors in a specific arrangement, as well as a given number of notes and/or items that will be randomly generated once the Player starts the game. \
Each room also has a predefined pool of furniture that can be found within. Furniture is also generated randomly at the start of each game \
and is used to interact with, potentially using an item in order to finding an item or note.

## Room Generation

The Layout of each house will be generated semi-randomly at the start of a game, including the room position and rotation, \
and which items/notes can be found within each room. \
Which items/notes **can** be found in what room is predetermined, but the actually generated items/notes are determined randomly.

## Floorplan

![Floorplan](./Raum%20Skizzen-Connections.png)

TODO: Add Furniture to each room

## Room List

### Front Yard (Starting Room)

Shape: Dead-End \
Items: 0 \
Notes: 0

Possible Connections:
* North:
  + [Corridor](#corridor)
  + [Kitchen](#kitchen)

### Cellar

Shape: Dead-End \
Items: 1-2 \
Notes: 0

Possible Connections:
* North:
  + [Corridor](#corridor)
  + [Kitchen](#kitchen)

Item-Pool:
* Key
* Backpack
* Flashlight
* Crowbar

### Kitchen

Shape: T-Shaped \
Items: 0-1 \
Notes: 0

Possible Connections: \
* East:
  + [Dining Room](#dining-room)
  + [Living Room](#living-room)
* South:
  + [Front Yard](#front-yard-starting-room)
  + [Cellar](#cellar)
  + [Corridor](#corridor)
* West:
  + [Corridor](#corridor)
  + [Basement](#basement)

Item-Pool:
* Knife
* Flashlight

### Attic

Shape: Dead-End \
Items: 1-3 \
Notes: 0-1

Possible Connections:
* South:
  + [Corridor](#corridor)
  + [Living Room](#living-room)

Item-Pool:
* Flashlight
* Crowbar
* Backpack
* Lock pick set

### Bathroom

Shape: Dead-End \
Items: 0-1 \
Notes: 1-3

Possible Connections:
* West:
  + [Living Room](#living-room)
  + [Bedroom](#bedroom)
  + [Corridor](#corridor)

Item-Pool:
* Key

### Bedroom

Shape: Corner \
Items: 0-1 \
Notes: 1

Possible Connections:
* East:
  + [Office](#office)
  + [Bathroom](#bathroom)
* South:
  + [Living Room](#living-room)
  + [Corridor](#corridor)

Item-Pool:
* Key
* Backpack
* Flashlight

### Office

Shape: Corner \
Items: 0 \
Notes: 1

Possible Connections:
* South:
  + [Living Room](#living-room)
  + [Corridor](#corridor)
* West:
  + [Bedroom](#bedroom)
  + [Dining Room](#dining-room)

### Dining Room

Shape: Straight \
Items: 0 \
Notes: 1-2

Possible Connections:
* East:
  + [Office](#office)
  + [Living Room](#living-room)
* West:
  + [Kitchen](#kitchen)
  + [Corridor](#corridor)

### Basement

Shape: Dead-End  \
Items: 1-2 \
Notes: 0

Possible Connections:
* East:
  + [Corridor](#corridor)
  + [Kitchen](#kitchen)

Item-Pool:
* Crowbar
* Flashlight
* Key
* Backpack
* Knife

### Living Room

Shape: T-Shaped \
Items: 1 \
Notes: 0-1

Possible Connections:
* North:
  + [Bedroom](#bedroom)
  + [Office](#office)
  + [Attic](#attic)
* East:
  + [Bathroom](#bathroom)
  + [Corridor](#corridor)
* West:
  + [Dining Room](#dining-room)
  + [Kitchen](#kitchen)
  + [Corridor](#corridor)

Item-Pool:
* Key
* Knife
* Lock Pick Set

### Corridor

Shape: Cross-Shaped \
Items: 0 \
Notes: 0

Possible Connections:
* North:
  + [Attic](#attic)
  + [Kitchen](#kitchen)
* East:
  + [Kitchen](#kitchen)
  + [Living Room](#living-room)
  + [Bathroom](#bathroom)
* South:
  + [Front Yard](#front-yard-starting-room)
  + [Cellar](#cellar)
* West:
  + [Living Room](#living-room)
  + [Basement](#basement)
