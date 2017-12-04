### Components
[Item](BP_Shelf#item)

### Variables
[Stocked](BP_Shelf#stocked)  
[StockedItemID](BP_Shelf#stockeditemid)  

### Functions
[PlayerPickUp](BP_Shelf#playerpickup)

### Events
[StockShelf](BP_Shelf#stockshelf)
[EmptyShelf](BP_Shelf#emptyshelf)

### Components
### Item
A billboard sprite used to visually indicate what item is being stored on the shelf.  

### Variables
### Stocked
A boolean used to indicate whether the shelf has an item placed on it.  

### StockedItemID
An integer used to indicate the type of item stocked on the shelf.  

### Functions
### PlayerPickUp
Called automatically by [TopDownCharacter's](TopDownCharacter) [PlaceItemOnShelf](TopDownCharacter#placeitemonshelf).  
Calls [EmptyShelf](BP_Shelf#emptyshelf) function and passes through the [StockedItemID](BP_Shelf#stockeditemid).  
Returns the sprite component of [Item](BP_Shelf#item), and returns [StockedItemID](BP_Shelf#stockeditemid).  

### EmptyShelf
Called automatically by [PlayerPickUp](BP_Shelf#playerpickup).  
Receives an integer value "StockedItemID".  
[Stocked](BP_Shelf#stocked) boolean is set to false.  
[StockedItemID](BP_Shelf#stockeditemid) is set to -1.  
Always returns as successful. Success return boolean was originally implemented to indicate whether a shelf had the correct item that a shopper wanted, when the game was a supermarket simulator.  

### Events
### StockShelf
Called automatically by [TopDownCharacter's](TopDownCharacter) [PlaceItemOnShelf](TopDownCharacter#placeitemonshelf).  
Receives an integer value "ItemID".  
Sets the [Stocked](BP_Shelf#stocked) boolean to true.  
Sets the [StockedItemID](BP_Shelf#stockeditemid) integer to the received value of ItemID.  
Passes the value of [StockedItemID](BP_Shelf#stockeditemid) through a switch and sets the sprite of the [Item](BP_Shelf#item) component to the corresponding sprite.  
Sets the [Item](BP_Shelf#item) component to visible.  