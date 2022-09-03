# Messages Configuration
Below are all of the messages you can edit within Blep Fishing, and descriptions for each.

For an easy-to-use web configuration panel, click [here](https://kunfury-blep.github.io/Messages.html)!

#### IMPORTANT THINGS TO NOTE:
- **ALL Messages must be contained within quotation marks, ex "Message"**
- **Color Codes are supported!** For a list of color codes, refer [here](https://htmlcolorcodes.com/minecraft-color-codes/).
- **Multi-line text is currently not supported**

# Messages.yml Sections

THIS PAGE IS UNDER CONSTRUCTION

## Fish Object:

### value: 
> Default: `"&2Value: {curr}{cost}"`

The message that will appear on the "Value" line in the lore for Blep Fish

`{curr}` - The Placeholder for the currency symbol, set in the config.yml [here](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Config#currency-symbol-).

`{cost}` - The Placeholder for the [Value](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Fish-Value) of the fish.

### length:
> Default: `"&8Length: {size}in."`

The message that will appear on the "Length" line in the lore for Blep Fish

`{size}` - The Placeholder for the fish length.

### caught:
> Default: `"&8Caught By: {player} on {date}"`

The message that will appear on the "Caught" line in the lore for Blep Fish.

`{player}` - The Placeholder for the Player's Username.

`{date}` - The Placeholder for the date the fish was caught.

### announce:
> Default: `"You just caught a {rarity} {fish}&f!"`

The message that will appear to players upon the catch of a Blep Fish

`{rarity}` - The Placeholder for the Rarity of the fish.

`{fish}` - The Placeholder for the Fish Name.

---

## Treasure:

### open:
> Default: `"&bRight-Click to &e&oOpen"`

The lore on a Casket providing instructions on how to use them.

### result:
> Default: `"You found {item} &finside the {casket}&f!"`

The message a player will receive after opening a Casket

`{item}` - Will return what item the player received.

`{casket}` - Will return with the name of the casket the player opened.

### noEcon:
> Default: `"Unable to open Casket. You would have found currency but no economy was found."`

The message a player will receive when attempting to open a casket, in which the result was money, when economy is not set up.

### bottle:
> Default: `"&dMessage in a Bottle"`

The name of the [Message in a Bottle](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Message-in-a-Bottle) item.

### letter:
> Default: `"&fCrumpled Letter"`

The name of the Crumpled Letter item, received from opening a [Message in a Bottle](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Message-in-a-Bottle).

---

## Tournament

### Type:

#### description:
> Default: `"Catch the {type} {fish} to win!"`

The description of the current tournament running, seen by players

`{type}` - The Placeholder for the type of tournament running.

`{fish}` - The Placeholder for the Fish Name.

#### largest:
> Default: `"Largest"`

The type description for the "Largest" Tournament type.

#### smallest:
> Default: `"Smallest"`

The type description for the "Smallest" Tournament type.

#### expensive:
> Default: `"Most Expensive"`

The type description for the "Most Expensive" Tournament type.

#### cheapest:
> Default: `"Cheapest"`

The type description for the "Cheapest" Tournament type.

#### score:
> Default: `"Best"`

The type description for the "Highest Score" Tournament type.

#### amount:
> Default: `"Most"`

The type description for the "Most Caught" Tournament type.

### noneCaughtItem:
> Default: `"No Fish Caught Yet"`

The message that appears in situations where no fish have been caught

### newBest:
> Default: `"{player} just took the top spot in the {tournament}&f with a {rarity} {fish}!"`

The message that is broadcasted to the server when a player takes the lead in a tournament.
> Can be toggled on/off with `Announce New Winner: True` in Tournaments.yml.

### allFish:
> Default: `"Fish"`

### noneCaught:
> Default: `"No {fish} were caught before the tournament ended, no rewards have been given."`

The message broadcasted to the server when a tournament ends with no qualifying participants

### start:
> Default: `"The {tournament} &fFishing Contest has begun!"`

The broadcast sent when a tournament is started

### leaderboard:
> Default: `"&l-- Tournament Leaderboard - Hover For Info --"`

The top line in the tournament leaderboard chat

### noRewards:
> Default: `"You do not have any rewards to claim."`

The message sent when a player attempts to claim rewards with `/bf claim` with no rewards available.

### claimRewards:
> Default: `"You have {amount} rewards left to be claimed!"`

The message sent to players notifying them of unclaimed rewards.

### claimRewards2:
> Default: `"Type &b/bf claim &fto receive them!"`

The second line of the message sent to players notifying them of unclaimed rewards.

### panelName:
> Default: `"Fishing Tournaments"`

### empty:
> Default: `"No Fishing Tournaments are currently running."`

### inactive:
> Default: `"Tournaments are not enabled on this server."`

### starting:
> Default: `"Starting {tournament}."`

### noTournament:
> Default: `"Please provide a valid tournament name."`

### noAction:
> Default: `"Please provide the type of tournament action you would like to perform."`

### noName:
> Default: `"Please provide the name of the tournament you would like to {action}."`

### cancel:
> Default: `"{tournament} successfully canceled."`

### notRunning:
> Default: `"{tournament} is not currently running."`

## Player Panel:

### title:
> Default: ``

### noTournaments:
> Default: ``

### singleTournament:
> Default: ``

### multiTournaments:
> Default: ``

### quests:
> Default: ``

### collection:
> Default: ``

### comingSoon:
> Default: ``

### Help:

This section contains all the lore messages located in the Blep Fishing Player panel, accessible with `/bf` or `/bf help`

#### title:
> Default: ``

#### lb:
> Default: ``

#### reload:
> Default: ``

#### claim:
> Default: ``

#### admin:
> Default: ``

#### tourney:
> Default: ``

#### getData:
> Default: ``

#### config:
> Default: ``

## Signs:

### fish:
> Default: ``

### market:
> Default: ``

### marketTitle:
> Default: ``

### noRank:
> Default: ``

### noFish:
> Default: ``

## System:

### announceCatch:
> Default: ``

### adminReq:
> Default: ``

### inventoryFull:
> Default: ``

### prefix:
> Default: ``

### noPerm:
> Default: ``

### noComm:
> Default: ``

### reload:
> Default: ``

### itemReceive:
> Default: ``

### debugFish:
> Default: ``

### debugEnabled:
> Default: ``

### debugDisabled:
> Default: ``

## Admin:

### panelTitle:
> Default: ``

### getDataClick:
> Default: ``

### Spawn:

This section contains all the messages that are returned to Admins using the `/bf spawn` command

#### noName:
> Default: ``

#### success:
> Default: ``

#### limit:
> Default: ``

#### validAmount:
> Default: ``

#### validFish:
> Default: ``

#### validTreasure:
> Default: ``

## Equipment:

### Fish Bag:

The lore, name, and messages pertaining to the [Fish Bag](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Fish-Bag) are located in this section.

#### basename:
> Default: ``

#### autoPickup:
> Default: ``

#### pickupEnabled:
> Default: ``

#### pickupDisabled:
> Default: ``

#### depositAll:
> Default: ``

#### upgradeReady:
> Default: ``

#### upgradeHint:
> Default: ``

#### descSmall:
> Default: ``

#### noSpace:
> Default: ``

#### noFish:
> Default: ``

#### addFish:
> Default: ``

#### oldVersion:
> Default: ``

#### stored:
> Default: ``

#### largest:
> Default: ``

#### withdrawSmall:
> Default: ``

#### withdrawLarge:
> Default: ``

#### shift:
> Default: ``

#### smallBag:
> Default: ``

#### medBag:
> Default: ``

#### largeBag:
> Default: ``

#### giantBag:
> Default: ``

## Economy:

### noValue:
> Default: ``

### confirmSellAll:
> Default: ``

### sellBagHint:
> Default: ``

### sellBagConfirm:
> Default: ``

### finishSale:
> Default: ``

### noEconomy:
> Default: ``

### noPlayer:
> Default: ``

## Endgame:

### areaname:
> Default: ``

### Compass:

#### name:
> Default: ``

#### lore:
> Default: ``

#### hint:
> Default: ``

#### announce:
> Default: ``

## PAPI

### Tournament:

#### default:
> Default: ``

#### notRunning:
> Default: ``

#### noneCaught:
> Default: `"None Caught"`

### Fish:

#### notFound:
> Default: `"Fish Not Found"`



# Default Config
<details>
<summary>Default messages.yml (As of 9/1/2022)</summary>

```yml
version: 1.2

Fish Object:
  value: "&2Value: {curr}{cost}"
  length: "&8Length: {size}in."
  caught: "&8Caught By: {player} on {date}"
  announce: "You just caught a {rarity} {fish}&f!"

Treasure:
  open: "&bRight-Click to &e&oOpen"
  result: "You found {item} &finside the {casket}&f!"
  noEcon: "Unable to open Casket. You would have found currency but no economy was found."
  bottle: "&dMessage in a Bottle"
  letter: "&fCrumpled Letter"

Tournament:
  Type:
    description: "Catch the {type} {fish} to win!"
    largest: "Largest"
    smallest: "Smallest"
    expensive: "Most Expensive"
    cheapest: "Cheapest"
    score: "Best"
    amount: "Most"
  noneCaughtItem: "No Fish Caught Yet"
  newBest: "{player} just took the top spot in the {tournament}&f with a {rarity} {fish}!"
  allFish: "Fish"
  noneCaught: "No {fish} were caught before the tournament ended, no rewards have been given."
  start: "The {tournament} &fFishing Contest has begun!"
  leaderboard: "&l-- Tournament Leaderboard - Hover For Info --"
  noRewards: "You do not have any rewards to claim."
  claimRewards: "You have {amount} rewards left to be claimed!"
  claimRewards2: "Type &b/bf claim &fto receive them!"
  panelName: "Fishing Tournaments"
  empty: "No Fishing Tournaments are currently running."
  inactive: "Tournaments are not enabled on this server."
  starting: "Starting {tournament}."
  noTournament: "Please provide a valid tournament name."
  noAction: "Please provide the type of tournament action you would like to perform."
  noName: "Please provide the name of the tournament you would like to {action}."
  cancel: "{tournament} successfully canceled."
  notRunning: "{tournament} is not currently running."

Player Panel:
  title: "Blep Panel"
  noTournaments: "No Tournaments Running"
  singleTournament: "Active Tournament"
  multiTournaments: "Active Tournaments"
  quests: "Daily Quests"
  collection: "Collection Log"
  comingSoon: "Coming Soon"

  Help:
    title: "&b[Blep Fishing Help]"
    lb: "&f/bf LB <fishname> &dDisplays the leaderboard for the fish."
    reload: "&f/bf Reload&d Reloads the Blep Fishing plugin."
    claim: "&f/bf Claim&d Claims any tournament rewards you may have."
    admin: "&f/bf Admin&d Brings up the Blep Fishing admin panel."
    tourney: "&f/bf Tournament&d Allows control of tournaments."
    getData: "&f/bf GetData&d Gets the binary data of the item in hand. Used for setting custom rewards."
    config: "&f/bf Config&d Gives link to the Configuration Web Panel."

Signs:
  fish: "Fish"
  market: "Market"
  marketTitle: "Fish Market"
  noRank: "Third line is not a number, defaulting to 1st place."
  noFish: "&4Fish Doesn't Exist"

System:
  announceCatch: "{player} just caught a {rarity} {fish} &fthat was {size}\" long!"
  adminReq: "You need to be an admin to do that."
  inventoryFull: "Your inventory is full, please clear some space and try again."
  prefix: "&b[BF]&f "
  noPerm: "Sorry, you don't have permission to do that."
  noComm: "&4Command not recognized."
  reload: "Blep Fishing reloaded successfully."
  itemReceive: "You received {amount} {item}!"
  debugFish: "Total Fish Count: {amount}"
  debugEnabled: "Enabled Debug Mode."
  debugDisabled: "Disabled Debug Mode."

Admin:
  panelTitle: "---Blep Fishing Admin Panel---"
  getDataClick: "Click me to copy data to clipboard!"
  Spawn:
    noName: "&4Please include what you wish to spawn"
    success: "Finished spawning {amount} {type}"
    limit: "&eAmount set to 100 to prevent crashing."
    validAmount: "&4Please enter a valid amount."
    validFish: "&4Please enter a valid fish Type."
    validTreasure: "&4Please include the treasure type you wish to spawn."

Equipment:
  Fish Bag:
    baseName: "Bag o' Fish"
    autoPickup: "&cLeft-Click While Holding to Toggle &e&oAuto-Pickup"
    pickupEnabled: "Auto Pickup Enabled."
    pickupDisabled: "Auto Pickup Disabled."
    depositAll: "&cShift Left-Click While Holding to Toggle &e&oDepositAll"
    upgradeReady: "Combine with a &e&o{upgrade}&f at a smithing table to upgrade!"
    upgradeHint: "Fill bag to &e&oUpgrade"
    descSmall: "Holds a small amount of fish"
    noSpace: "There is no more space in that bag."
    noFish: "No fish found in inventory."
    addFish: "Added {amount} to the bag."
    oldVersion: "&cThat fish is from a previous version and is unable to be stored in the bag."
    stored: "&bAmount Stored: &f{amount}"
    largest: "&bLargest Fish: &f{size}\""
    withdrawSmall: "Left-Click to Withdraw &e&oSmallest"
    withdrawLarge: "Right-Click to Withdraw &e&oLargest"
    shift: "&c&oHold Shift to Withdraw &eAll"
    smallBag: "Small Bag o' Fish"
    medBag: "Medium Bag o' Fish"
    largeBag: "Large Bag o' Fish"
    giantBag: "Giant Bag o' Fish"

Economy:
  noValue: "Those fish aren't worth anything."
  confirmSellAll: "Sell all fish? Sneak Right-Click again to confirm."
  sellBagHint: "Sneak Right-Click to sell all fish in bag."
  sellBagConfirm: "Sell all fish in bag? Sneak Right-Click again to confirm."
  finishSale: "Sold {amount} fish for ${total}."
  noEconomy: "No economy plugin found."
  noPlayer: "That player could not be found."

Endgame:
  areaName: "All Blue"
  Compass:
    name: "&o&bCompass to the All Blue"
    lore: "It really does exist..."
    hint: "&bRight-Click to &o&eFocus"
    announce: "&7You feel a warm breeze in the air and hear Seagulls in the distant {direction}."

PAPI:
  Tournament:
    default: "{tournament}&f - {fish} - {time}"
    notRunning: "Not Running"
    noneCaught: "None Caught"
  Fish:
    notFound: "Fish Not Found"
```

</details>