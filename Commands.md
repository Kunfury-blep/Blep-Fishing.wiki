# Blep Fishing Commands
All commands begin with /bf, followed by the following
* reload
* leaderboard
* fish
* sell
* sellall
* sellfor

## Reload
Permission: bf.reload

Use: /bf reload

Reloads the plugin, useful for reinitializing any values that may have changed inside of the config
## Leaderboard
Alias: lb, leader

Use: /bf lb [fish] <position>

Displays a leaderboard of the selected fish. If "all" is entered, will show a leaderboard of all fish together. If a position is entered, the leaderboard will start from that spot.
## Fish
Permission: bf.listFish

Use: /bf fish

Displays a list of all fish in chat, useful for debugging the plugin. Will be expanded upon in the future to provide the ability to hover each fish name to show details such as max/min size and areas they can be caught at.
## Sell
Permission: bf.sell

Use: /bf sell

Sells the fish currently held in the players hand
## SellAll
Permission: bf.sellall

Use: /bf sellall

Sells all fish in the players inventory
## SellFor
Permission: bf.sellfor

Use: /bf sellfor [player]

This command was implemented for unofficial [Citizens Support](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Citizens-Support). When entered, the chosen player will be treated as if they had right clicked a fish market sign. Selling the fish currently held, or selling all if they are sneaking.

## Tournament
Permission: bf.admin

Description: Lets the user interact with actively running commands.

Use: /bf Tournament [action] [tournament name]

Available Actions:
* START - Starts the named tournament if it is not currently running
* FINISH - Completes the named tournament and rewards players as normal
* CANCEL - Stops a tournament without rewarding any players