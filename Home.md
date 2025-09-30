## Summary and Goal
The player is a Thief who breaks into a house to steal from a safe. \
The house has different rooms, each will be randomly generated with different items, notes, and people. \
The player can pick up notes without limit, but can only carry a limited number of items. \
The number of items the player can carry depends on the weight of the item, as well as if the player has a bag or not. \
The player can hold either 2 items with a total weight of up to 4 in their hands. (One item per hand) \
The backpack allows the player to carry an additional 3 items, regardless of their weight. \
Certain actions can only be done if the player has at least one hand free. \
The player can also find a bag in one of the rooms, which will increase their carrying capacity by 3. \
Storing and retrieving items from the backpack takes time. \
Items that are stashed in the backpack cannot be used until they are retrieved. \
The player can find notes in some rooms, which may contain clues about the location of the safe, or how to open it. \
Each action takes a certain amount of time.

**Win condition** \
The goal is to find and open the safe and leave the house with its contents within a given time-limit. 

**Fail Condition** \
If the time limit runs out before the player can retrieve the contents of the safe and leave the house, the game is over.

## Class Diagram

![Class Diagram](class_diagram.png)