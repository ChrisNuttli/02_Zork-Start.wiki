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

``` plantuml
@startuml
Enum ConditionType {
	Discover
	Unlock
}

Interface Condition {
	-ConditionType conditionType
}

Abstract Collectable {
	+Condition conditionEffect
	+Condition discoveryCondition
	+void collect()
}
Abstract Note {
	-String notecontent
	+Note(String content)
}
Abstract Item {
	-String itemname
	+Item(String itemname)
}
Abstract Room {
	-final String roomname
	-Furniture[] furniture
	+HashMap<Direction, Door> doors
	+Room(String roomname, HashMap<Direction, Door> doors)
	+void scan()
}
Abstract Furniture {
	-final String furniturename
	+int discoveryConditionCount
	+Condition[] unlockConditions
	+Collectable collectable
	+Furniture(String furniturename)
	+void check()
}

Class Game {
	-HashMap<String, Action> commandList
	-Parser parser
	-Player player
	+parseCommand(String input)
}
Interface Action {
	-String successMsg
	-String failMsg
	+bool executeAction(String ...args)
}
Class Command {
	-String commandname
	-Action action
	+Command(String commandname, Action action)
	+executeAction(String ...args)
}

Class HelpAction
Class MoveAction
Class ScanAction
Class CheckAction
Class TakeAction
Class DropAction
Class StashAction
Class FetchAction

Class Parser {
	-String invalidInputMsg
	+parseCommand(String input)
}

Class House {
	-Room[] floorPlan
	+generateFloorPlan()
}

Class Player {
	-Collectable[] inventory
	-boolean openedSafe
}

Class Backpack {
	-Collectable[] contents
}

Class CombinationLockNote
Class Crowbar
Class Flashlight
Class ItemLocationNote
Class Key
Class Knife
Class LockpickSet
Class TimeExtendNote

Class Bed
Class Chair
Class Cupboard
Class Door
Class Fridge
Class Safe
Class Sink
Class Table
Class Toilet
Class Wardrobe
Class WashingMachine
Class Winerack

Class Attic
Class Basement
Class Bathroom
Class Bedroom
Class Cellar
Class DiningRoom
Class FrontYard
Class Kitchen
Class LivingRoom
Class Office

House *-- Room

Room <|-- Attic
Room <|-- Basement
Room <|-- Bathroom
Room <|-- Bedroom
Room <|-- Cellar
Room <|-- DiningRoom
Room <|-- FrontYard
Room <|-- Kitchen
Room <|-- LivingRoom
Room <|-- Office

Furniture <|-- Bed
Furniture <|-- Chair
Furniture <|-- Cupboard
Furniture <|-- Door
Furniture <|-- Fridge
Furniture <|-- Safe
Furniture <|-- Sink
Furniture <|-- Table
Furniture <|-- Toilet
Furniture <|-- Wardrobe
Furniture <|-- WashingMachine
Furniture <|-- Winerack

Collectable <|-- Note
Collectable <|-- Item

Item <|-- Backpack
Item <|-- Crowbar
Item <|-- Flashlight
Item <|-- Key
Item <|-- Knife
Item <|-- LockpickSet

Note <|-- ItemLocationNote
Note <|-- CombinationLockNote
Note <|-- TimeExtendNote

Room *-- Door
Room o-- Furniture
Furniture o-- Collectable

Game *-- Parser
Parser -- Command
Action *-- Command
Game *-- House
Game *-- Player
Room o-- Player
Player o-- Collectable

Item -- ItemLocationNote
Safe -- CombinationLockNote
Safe -- Key

Command -- Room
Command -- Furniture
Command -- Collectable
Command -- Player
Command -- Game

Action <|.. HelpAction
Action <|.. MoveAction
Action <|.. ScanAction
Action <|.. CheckAction
Action <|.. TakeAction
Action <|.. DropAction
Action <|.. StashAction
Action <|.. FetchAction

ConditionType -- Condition
Furniture *-- Condition
Collectable *-- Condition
@enduml

```