### Components
[InteractSphere](TopDownCharacter#interactsphere)
### Variables
[Carrying](TopDownCharacter#carrying)  
[ItemID](TopDownCharacter#itemid)  
### Events
[InputAction Interact](TopDownCharacter#inputaction-interact)  
[InteractSpreadCheck](TopDownCharacter#interactspreadcheck)  
[InteractSuccess](TopDownCharacter#interactsuccess)  
[InteractWithObject](TopDownCharacter#interactwithobject)  
[PlaceItemOnShelf](TopDownCharacter#placeitemonshelf)  
[GetItem](TopDownCharacter#getitem)  
[ServeDrink](TopDownCharacter#servedrink)  
[ClearTable](TopDownCharacter#cleartable)  
[DownSink](TopDownCharacter#downsink)  

### Components
### InteractSphere
A sphere collision component used to validate if interactive objects are within a specified distance of the player.  

### Variables
### Carrying
A boolean used to indicate whether the player is currently carrying an item.

### ItemID
An integer used to indicate the type of item being carried by the player.

### Events
### InputAction Interact
Mapped to [space] and [face down].  
Performs a line trace in the direction the player character is facing.  
* If an object is hit, then the hit object is passed to the [InteractSuccess](TopDownCharacter#interactsuccess) event.  
* If an object is not hit, then the [InteractSpreadCheck](TopDownCharacter#interactspreadcheck) event is called.

### InteractSpreadCheck
Called automatically by [InputAction Interact](TopDownCharacter#inputaction-interact) when an object is not hit.  
Performs two line traces with a spread of 30° in the direction the player character is facing.  
* If an object is hit, then the hit object is passed to the [InteractSuccess](TopDownCharacter#interactsuccess) event.  
* If an object is not hit, then there is no object for the player to interact with.

### InteractSuccess
Called automatically by [InputAction Interact](TopDownCharacter#inputaction-interact) and [InteractSpreadCheck](TopDownCharacter#interactspreadcheck) when an object is hit by line trace.  
Checks that the object hit is overlapped by [InteractSphere](TopDownCharacter#interactsphere).  
If the object hit is overlapped by InteractSphere, then the object is passed to the [InteractWithObject](TopDownCharacter#interactwithobject) event.  
If the object hit is not overlapped by InteractSphere, then the object is outside of the player character's influence.  

### InteractWithObject
Called automatically by [InteractSuccess](TopDownCharacter#interactsuccess).   
Receives a reference to a hit actor.    
Passes the name of the hit object through a switch.  
If the name of the object matches a valid name in the switch then the corresponding execution path is followed.  
* [BP_Shelf](BP_Shelf): Casts hit object reference to [BP_Shelf](BP_Shelf) and passes this to the [PlaceItemOnShelf](TopDownCharacter#placeitemonshelf) event.  
* [BP_Crate](BP_Crate): Casts hit object reference to [BP_Crate](BP_Crate). Calls [GetItemID](BP_Crate#getitemid) function in [BP_Crate](BP_Crate) and returns the item ID held by the crate. This item ID integer is passed to the [GetItem](TopDownCharacter#getitem) event.  
* [BP_Table](BP_Table): Casts hit object reference to [BP_Table](BP_Table). The execution path branches according to the [Carrying](TopDownCharacter#carrying) boolean.  
1. If the player is [Carrying](TopDownCharacter#carrying) an item, the [ServeDrink](TopDownCharacter#servedrink) event is called and passed a reference to the [BP_Table](BP_Table) hit.  
2. If the player is not [Carrying](TopDownCharacter#carrying) an item, the [ClearTable](TopDownCharacter#cleartable) event is called and passed a reference to the [BP_Table](BP_Table) hit.  
* [BP_Sink](BP_Sink): Calls [DownSink](TopDownCharacter#downsink) event.

### PlaceItemOnShelf
Called automatically by [InteractWithObject](TopDownCharacter#interactwithobject).  
Receives a reference to an instance of [BP_Shelf](BP_Shelf).  
This event can perform one of two actions.  
* If the player is [carrying](TopDownCharacter#carrying) an item, and the [BP_Shelf](BP_Shelf) is not [stocked](BP_Shelf#stocked):  
1. The [Item](BP_Shelf#item) sprite of the [BP_Shelf](BP_Shelf) is set to visible.  
2. [StockShelf](BP_Shelf#stockshelf) is called in the [BP_Shelf](BP_Shelf) and passed the [ItemID](TopDownCharacter#itemid) held by the player.
3. The [Carrying](TopDownCharacter#carrying) boolean of the player is set to false.
* If the player is not [carrying](TopDownCharacter#carrying) an item, and the [BP_Shelf](BP_Shelf) is [stocked](BP_Shelf#stocked):  
1. The [PlayerPickUp](BP_Shelf#playerpickup) function in the [BP_Shelf](BP_Shelf) is called and returns a DrinkID integer that is set as the value of the player's [ItemID](TopDownCharacter#itemid).
2. The [PlayerPickUp](BP_Shelf#playerpickup) function also returns a sprite that is set as the sprite of the player's held item; the player's held item sprite is set to visible.
3. The [Carrying](TopDownCharacter#carrying) boolean of the player is set to true.  
* If the player is not [carrying](TopDownCharacter#carrying) an item and the [BP_Shelf](BP_Shelf) is not [stocked](BP_Shelf#stocked), nothing happens as both the player's hands and the shelf are empty.  
* If the player is [carrying](TopDownCharacter#carrying) an item and the [BP_Shelf](BP_Shelf) is [stocked](BP_Shelf#stocked), nothing happens as both the player's hands and the shelf are full.  

### GetItem

### ServeDrink

### ClearTable

### DownSink