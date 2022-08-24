# Blep Fishing Commands
This page will give details about available commands within Blep Fishing

# Player Commands
## Leaderboard
>Displays a leaderboard of the selected fish. If "all" is entered, will show a leaderboard of all fish together. If a position is entered, the leaderboard will start from that spot.

**Aliases:** `lb`, `leader`

**Usage:** `/bf lb [fish]`

## Fish
>Displays a list of all fish in chat, useful for debugging the plugin. Will be expanded upon in the future to provide the ability to hover each fish name to show details such as max/min size and areas they can be caught at.

**Permission:** `bf.listFish`

**Usage:** `/bf fish`

## Sell
>Sells the fish currently held in the player's hand

**Permission:** `bf.sell`

**Usage:** `/bf sell`

## SellAll
>Sells all fish in the player's inventory

**Permission:** `bf.sellall`

**Usage:** `/bf sellall`

## SellFor
>This command was implemented for unofficial Citizens Support. When entered, the chosen player will be treated as if they had right-clicked a fish market sign. Selling the fish currently held, or selling all if they are sneaking.

**Permission:** `bf.sellfor`

**Usage:** `/bf sellfor [player]`

## Claim
>Claims tournament rewards

**Permission:** `?`

**Usage:** `/bf claim`

# Admin Commands
## Config
>Sends a link to configuration web panel

**Permission:** `bf.admin`

**Usage:** `/bf Config`

## Reload
>Reloads the plugin, useful for reinitializing any values that may have changed inside of the config

**Permission:** `bf.reload`

**Usage:** `/bf reload`

## Tournament
>Lets the user interact with actively running tournaments.

**Permission:** `bf.admin`

**Usage:** `/bf Tournament _[action]_ [tournament name]`

Available _Actions_:

- `START` - Starts the named tournament if it is not currently running
- `FINISH` - Completes the named tournament and rewards players as normal
- `CANCEL` - Stops a tournament without rewarding any players

## Admin
>Opens the admin control panel

**Permission:** `bf.admin`

**Usage:** `/bf admin`

## GetData
>Copies binary data for the item in your hand, and sends a clickable message to copy it to your clipboard. Used for adding custom items into Caskets or Tournament rewards.

**Permission:** `bf.admin`

**Usage:** `/bf GetData`

## Debug
>Enables/Disables debug mode

**Permission:** `bf.admin`

**Usage:** `/bf debug`

## Spawn
>Triggers a fake catch event for the player that initiated the command. Useful for testing fish or treasure changes.

**Permission:** `bf.admin`

**Usage:** `/bf spawn [type]`

Current Types:

`FISH`
> Will give a random fish

`FISH [name]`
> Will give the specified fish

`TREASURE [type]`
> Will give the specified treasure type. Current treasure types:

- CASKET
- COMPASS
- COMPASS_PIECE
- MESSAGE_BOTTLE