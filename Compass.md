# Compass
The "Compass to the All Blue" is a custom compass introduced with Blep Fishing, that allows for expansive and feature-rich endgame content. 

## Crafting
The "Compass to the All Blue" can be combined at a smithing table using compass pieces fished up by the player. 

## Compass Pieces

![Compass Piece](https://i.imgur.com/lyD219P.png)

Compass Pieces can be fished up by players.

When you Right-Click with a compass piece equipped, a configurable message will pop-up displaying a hint to the next location they should fish in to find another compass piece.
<details>
<summary>Biome Hint Message</summary>

![](https://github.com/Nibrock/nibrock/blob/main/assets/blepassets/nextbiomehint.png?raw=true)

</details>

There is a unique compass piece found in each area from the config that has the config option enabled.

```yml
  Ocean:
    Has Compass: true
```

If you have a specific piece in your inventory, you cannot fish up another. This is to prevent fishing up duplicates.

In the default config, there are 5 different areas you can fish up compass pieces in: **Cold**, **Temperate**, **Jungle**, **Ocean**, and **Dry**.

There will be another Compass Piece created and available to catch for every area you add with the compass config line set to `Has Compass: true`

## Use
After combining all Compass Pieces, the player will receive the "Compass to the All Blue".

Players will never be provided with coordinates to the All Blue, and instead, must use proximity hints provided by the Compass.

Right-Clicking with the Compass will give a hint regarding their proximity to the All Blue.

<details>
<summary>Proximity Message</summary>

![](https://github.com/Nibrock/nibrock/blob/main/assets/blepassets/distancehintlong.png?raw=true)
</details>
