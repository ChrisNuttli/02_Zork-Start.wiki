## Summary
Players can perform different actions to reach their goal. \
Each action (with some exceptions) will cost the player time, so they are incentivized to choose their Actions deliberately.

## Command List

`help` \
Description: Displays a list of available commands and their descriptions. \
Time: 0 min

`move` <direction> \
Description: Moves the player in the specified direction (north, south, east, west) \
Time: 15 min \
Example: move north

`scan` \
Description: Scans the current room and provides a description of the room, including what furniture it contains \
and if anyone occupies it. \
Time: 0 min

`check` <furniture> \
Description: Examines the specified furniture and reveals any hidden items if the right conditions are met. \
Time: 5 min \
Example: check table

`take` <item> \
Description: Takes the specified item and adds it to the player's inventory if they have enough space. \
Time: 5 min \
Example: take key

`drop` <item> \
Description: Drops the specified item from the player's hand and leaves it in the current room. \
Time: 0 min \
Example: drop key

`stash` <item> \
Description: Stashes the specified item in the player's backpack if they have one and if there is enough space. \
Time: 5 min \
Example: stash key

`fetch` <item> \
Description: Retrieves the specified item from the player's backpack if they have one and if the item is in the backpack. \
Time: 5 min \
Example: fetch key