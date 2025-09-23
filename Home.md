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

https://www.plantuml.com/plantuml/dpng/L97RKi9038RlUGeUHQoY3XuSS8RnCjscDDFT3PDDLTxUBTDiomNq_vB-EQHtIK5q27wrgPCAE5rNx3qwXThZ77ndNT2BOfXfpxoWxI2HT11ShIeFAQsV8E0adtb8fYiE0M9pIqUM9asXJv24Ok3Xac6YUt3zEVzcSqqHb3Y-ikl7MIqZ_5k35Tdc_yxJgTCfCEwH7LVdmhN3Ywb8hKN7qcTo_G7D_aK17_yKOtCrst1Obkg0nFHmhXd4KW_CPIgXvcHD3j0MIR6tHkF7CCtaomJ7N56uneAfetXw0vSV9PYbZCUQUADAhXmoOS2e1RKJvZ1lig0AlGUn-IdcHlivknME-Zqlk2Dr7KQx7VtSllxHjkJ-sog36uPX60R-CuNV0R917zse2tJuoYIa2zXyOkXSexH2AjKoEMATrsKN7VkvNj-g9PCQgQ2M2sh9a9ODG3eG-R2v0eHh0ESgO_nH4iX-28WnWiiXmMoLeFPCC9adc5qKq7OAYg-2Xy5o5wSnGxpbT0Nr73dsKpMv1dM28QGOgCXIERRKz-WUMufnnf-j72cn6y6t6Sv-QQe-LKrxQ9GuVQYpUppkiptllAm2Co6zwaVtESbHfOXImx9rK7lvK-0-FRLZ6sizD8CzDtuKTeofwG7G_qGz0Y7-QBohmVLf-W40

```plantuml
@startuml
Abstract Collectable
Abstract Note
Abstract Item
Abstract Room
Abstract Furniture

Class Game
Class House
Class Command
Class CommandWords
Class Parser
Class Player

Class Backpack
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
Command *-- CommandWords
Game *-- House
Game *-- Player
Room o-- Player
Player o-- Collectable

Item -- ItemLocationNote
Safe -- CombinationLockNote
Safe -- Key

Command -- Room
Command -- Furniture
Command -- Item
Command -- Player
Command -- Game
@enduml
```