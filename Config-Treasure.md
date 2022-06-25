Placeholder for description of the Treasure Config




## Drop Table

The drop table has three options for treasure types: Money, Simple Items, and Complex Items

### Money

`CASH: <Amount>`

ex: 

`CASH: 1500` Would give the player 1500 currency through the economy.


### Simple Items

`ITEM: <Item Type> <Amount>`

ex: 

`ITEM: DIAMOND_BLOCK 5` Would give the player 5 Diamond Blocks


### Complex Items

Complex items can be a little strange to setup initially but allow you to define specific items to use as rewards. Meaning any custom item created through other plugins should be fully compatible!

`BYTE: <Item Data>`

The item data of an item can be obtained by running /bf GetData which will copy the data of the item held in your hand onto your systems clipboard.

ex:
`BYTE: 


