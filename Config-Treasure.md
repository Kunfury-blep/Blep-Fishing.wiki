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

Example Usage:

`BYTE: rO0ABXNyABpvcmcuYnVra2l0LnV0aWwuaW8uV3JhcHBlcvJQR+zxEm8FAgABTAADbWFwdAAPTGph
dmEvdXRpbC9NYXA7eHBzcgA1Y29tLmdvb2dsZS5jb21tb24uY29sbGVjdC5JbW11dGFibGVNYXAk
U2VyaWFsaXplZEZvcm0AAAAAAAAAAAIAAkwABGtleXN0ABJMamF2YS9sYW5nL09iamVjdDtMAAZ2
YWx1ZXNxAH4ABHhwdXIAE1tMamF2YS5sYW5nLk9iamVjdDuQzlifEHMpbAIAAHhwAAAABHQAAj09
dAABdnQABHR5cGV0AARtZXRhdXEAfgAGAAAABHQAHm9yZy5idWtraXQuaW52ZW50b3J5Lkl0ZW1T
dGFja3NyABFqYXZhLmxhbmcuSW50ZWdlchLioKT3gYc4AgABSQAFdmFsdWV4cgAQamF2YS5sYW5n
Lk51bWJlcoaslR0LlOCLAgAAeHAAAAwhdAALRklTSElOR19ST0RzcQB+AABzcQB+AAN1cQB+AAYA
AAAEcQB+AAh0AAltZXRhLXR5cGV0AAxkaXNwbGF5LW5hbWV0AAhlbmNoYW50c3VxAH4ABgAAAAR0
AAhJdGVtTWV0YXQAClVOU1BFQ0lGSUN0ABl7InRleHQiOiJSb2Qgb2YgRGVzdGlueSJ9c3EAfgAD
dXEAfgAGAAAAA3QABExVUkV0AAdNRU5ESU5HdAAKRFVSQUJJTElUWXVxAH4ABgAAAANzcQB+AA4A
AAADc3EAfgAOAAAAAXEAfgAi`


