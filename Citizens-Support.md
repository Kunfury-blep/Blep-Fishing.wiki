This page will detail how to setup Blep Fishing to work with the [Citizens](https://www.spigotmc.org/resources/citizens.13811/) plugin

# [NPC Commands](https://wiki.citizensnpcs.co/NPC_Commands)
NPC Commands give Citizens the ability to run commands either as the server OR as the player clicking on the NPC. 

To allow NPCs from Citizens to work as Blep Fishing markets simply run the command

> /npc command add bf sellfor \<p>

while looking at them and it will begin working immediately. The \<p> is used by the Citizens plugin to insert the using players name into the command being run.

**NOTE**: Citizens does not detect right clicks if a player is sneaking, so selling all fish at once and the selling of all fish in the [Fish Bag](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Fish-Bag) are not currently supported.