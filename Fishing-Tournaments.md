Fishing Tournaments are a great way to keep players interested in your server! With the overhaul to the system, Blep Fishing now supports a VASTLY improved tournament scheduling system in the form of the tournaments.yml file in your Blep Fishing plugin folder.

# Tournament Controls
### Commands
Tournament commands can be viewed on the [command page](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Commands#tournament).


# Config Options

### Mode
The mode of the tournament, current options are DAY or HOUR

`
  Mode: DAY 
`


### Type
Which type of tournament will be created. Current options are:  
* LARGEST - Largest fish caught wins
* SMALLEST - Smallest fish caught wins
* EXPENSIVE - The catch that is worth the _most _wins (Requires an economy)
* CHEAPEST - The catch that is worth the _least _wins (Requires an economy)
* AMOUNT - Whoever catches the most fish wins
* SCORE - The fish which is the best combination of rarity and size wins

`
  Type: LARGEST
`



### Duration
How long, in hours, the tournament will last. Non-Whole numbers are supported

`
   Duration: 12
`

### Fish Type
The type of fish the tournament is for. This can be either the name of a fish defined in the base config or one of the following options:
* ALL - Any fish caught will count towards this tournament
* RANDOM = Each time the contest is run, a random fish type will be chosen

`
  Fish Type: Bluegill
`

### Announce New Winner
Defines whether or not it will be announced in chat when a player takes the top spot on a tournament.

`
Announce New Winner: true
`

### Use Bossbar
Whether the tournament will have an associated bossbar displayed to players

`
  Use Bossbar: true 
`


### Bossbar Timer
Determines if the remaining time will be shown on the bossbar

`
  Bossbar Timer: true
`


### Bossbar Percent
The percent at which the Bossbar will become visible

`
  Bossbar Percent: 10
`

### Bossbar Timer Percent
The percent at which the timer will show on the bossbar (Requires the bossbar to be visible AND the timer to be enabled)

`
  Bossbar Timer Percent: 100
`

### Bossbar Color
The color the bossbar will use. Available options:
* BLUE
* GREEN
* PINK
* PURPLE
* RED
* WHITE
* YELLOW

`
  Bossbar Color: PINK
`

### Max Amount
The max amount of fish that can be caught before the tournament ends. Leave to 0 for no limit

`
  Max Amount: 0
`

### Minimum Players
The number of players required to be online before the tournament will start

`
  Minimum Players: 5
`

### Minimum Fish
The minimum number of fish a player must catch to be considered a part of the tournament

`
  Minimum Fish: 1 
`

### Rewards
Rewards define the different rewards players will receive depending on where they place in the tournament. Any number is viable and "DEFAULT" will be given to all participants.

Additional information on reward options, as well as how to give more complex custom items, can be found in the [Treasure Config](https://github.com/Kunfury-blep/Blep-Fishing/wiki/Config-Treasure)section.

```
 Rewards:
    1:
      - 'CASH: 1000'
      - 'ITEM: DIAMOND 4'
      - 'ITEM: DIAMOND 8'
    2:
      - 'CASH: 500'
      - 'ITEM: SEA_LANTERN 1'
      - 'ITEM: TURTLE_EGG 1'
    3:
      - 'ITEM: SEA_PICKLE 1'
    Default:
      - 'TEXT: Sorry, you did not win anything.'
```


# Default Config
```
'&6Weekend Tournament':
  Mode: DAY #DAY, HOUR
  Type: LARGEST #LARGEST, SMALLEST, EXPENSIVE, CHEAPEST, AMOUNT, SCORE
  Duration: 12 #How long, in hours, the tournament will last
  Fish Type: ALL
  Use Bossbar: true #Show bossbar with for time of the tournament
  Bossbar Timer: true #Show time remaining on bossbar
  Bossbar Percent: 10 #What percentage the torunament will show for
  Bossbar Timer Percent: 100 #What percentage will the timer show on the bossbar
  Bossbar Color: PINK #BLUE, GREEN, PINK, PURPLE, RED, WHITE, YELLOW
  Max Amount: 0 #Max amount of fish that can be caught before the tournament ends. Leave to 0 for no limit
  Minimum Players: 5 #Amount of players required to be online
  Minimum Fish: 1 #Minimum fish a player must catch to be considered a part of the tournament
  Start Delay: 8 #Hours to delay before starting the tournament
  Cooldown: 4 #The amount of hours between each tournament
  Days: #Days of the week the tournament will run on. Only used on 'DAY' Mode
    - SATURDAY
    - SUNDAY
  Rewards:
    1:
      - 'CASH: 1000'
      - 'ITEM: DIAMOND 4'
      - 'ITEM: DIAMOND 8'
    2:
      - 'CASH: 500'
      - 'ITEM: SEA_LANTERN 1'
      - 'ITEM: TURTLE_EGG 1'
    3:
      - 'ITEM: SEA_PICKLE 1'
    Default:
      - 'TEXT: Sorry, you did not win anything.'

'&bBluegill Bonanza':
  Mode: HOUR
  Type: AMOUNT
  Duration: 4
  Cooldown: 8
  Start Delay: 0
  Fish Type: Bluegill
  Use Bossbar: true
  Bossbar Timer: true
  Bossbar Percent: 100
  Bossbar Timer Percent: 100
  Bossbar Color: BLUE
  Max Amount: 100
  Minimum Players: 0
  Rewards:
    1:
      - 'CASH: 1000'
      - 'ITEM: DIAMOND 4'
      - 'ITEM: DIAMOND 8'
    2:
      - 'CASH: 500'
      - 'ITEM: SEA_LANTERN 1'
      - 'ITEM: TURTLE_EGG 1'
    3:
      - 'ITEM: SEA_PICKLE 1'

'&bBest &3Bass':
  Mode: HOUR
  Type: SCORE
  Duration: 12
  Delay: 24 #The amount of hours between each tournament. Only used on 'HOUR' Mode
  Start Delay: 8 #Hours to delay before starting the tournament
  Fish Type: Smallmouth Bass
  Use Bossbar: true
  Bossbar Timer: false
  Bossbar Percent: 5
  Bossbar Timer Percent: 5
  Bossbar Color: GREEN
  Max Amount: 0
  Minimum Players: 5
  Rewards:
    1:
      - 'CASH: 1000'
      - 'ITEM: DIAMOND 4'
      - 'ITEM: DIAMOND 8'
    2:
      - 'CASH: 500'
      - 'ITEM: SEA_LANTERN 1'
      - 'ITEM: TURTLE_EGG 1'
    3:
      - 'ITEM: SEA_PICKLE 1'
```