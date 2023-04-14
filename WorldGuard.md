# Custom Flags
- bf-area \<Area Name>
  - Sets the Region to be treated as a specific [Fishing Area](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Config#areas)
- bf-fish \<Fish Name>
  - Sets the Region so that only that specific type of fish can be caught there.
- bf-endgame \<True/False>
  - Areas with this flag enabled will be treated as if it were the [All Blue](https://github.com/Kunfury-blep/Blep-Fishing/wiki/All-Blue), meaning ALL fish can be caught in it.


If multiple regions overlap where the player is fishing from, the flags will be combined and they will have a fish spawned following the normal rules in those areas. 

For example, if a player is fishing in a spot with two regions defined on it that have the following flags:

![](https://i.imgur.com/caTSw54.png)
![](https://i.imgur.com/1Aigiax.png)

They will be able catch either a Bluegill or a Catfish, the area flag will be ignored as it is always ignored if there is a fish flag defined.