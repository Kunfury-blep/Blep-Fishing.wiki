[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) is a framework that allows plugins to display information from other plugins which implement the API.

# Placeholders

Currently there is only one type of placeholder that can be made through Blep Fishing, though it is highly configurable.

* **`%bf_top {Fish Name} {PLAYER, FISH, SIZE, COST, RARITY, DATE, SCORE}%`**
* **`%bf_Fish {PLAYER, FISH, SIZE, COST, RARITY, DATE, SCORE} <fish ID>%`**
* **`%bf_tournament {NAME, TIME, FISH_TYPE, PROGRESS, WINNER} <tournament name>`**

# Examples
  * %bf_top Bluegill 1%  - This will return varied info on the best Bluegill that has been caught
  * %bf_top Bluegill 1 Player% - This will return the name of the player who caught the largest Bluegill 
  * %bf_tournament Time &bBluegill Bonanza% - Returns the time remaining in the Bluegill Bonanza tournament
  * %bf_Fish Player c9287d6f-94f7-4746-bcca-f79419295c9e%  - Returns the name of the player who caught the provided fish

# Placeholder Elements
This section will go over each of the elements of the placeholder and what they reference

### Top/Fish
* Fish Name - This is the name of the fish that info will be gathered on. It can be substituted for "ALL" to display info for all fish
* Player - The name of the player who caught the fish
* Fish - The name of the caught fish
* Size - The size of the fish that was caught. This displays the value only, no symbols
* Cost - The value of the caught fish. Again, this displays only the value
* Rarity - This displays the rarity of the fish, with the prefix defined in the config
* Date - The date that the fish was caught
* Score - The score of the fish that was caught, this is normally hidden from players and is used for rankings during tournaments.

### Tournaments
* NAME - The formatted name of the tournament
* TIME - Time remaining for the current tournament
* FISH_TYPE - The fish that needs to be caught
* PROGRESS - Percentage complete of the tournament
* WINNER - The player who is currently winning
* \<tournament name> - The name of the tournament you want to create. Make sure to include the full name including color codes from the tournaments.yml file