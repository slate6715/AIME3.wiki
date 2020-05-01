All game elements are defined by hierarchical classes using Object-Oriented Programming. What this means is that a Player is also an Organism which is also an Entity. A Non-Player Character (NPC) is also an Organism which is, as mentioned, an Entity. Every interact-able element in the MUD is an Entity with a unique ID that is in the format "<zone>@<unique_name>". When a user calls a command like "look", the MUD engine looks up the Action "look", which is an Entity with the unique ID "action@look" (Actions are in the zone "action"). 

The mud hierarchy is defined by the following diagram:

![Class Structure](https://github.com/slate6715/AIME3/blob/master/manual/ClassStruct.jpg)