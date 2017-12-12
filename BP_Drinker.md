## Components
[Patience](BP_Drinker#patience)  
[SpeechSprite](BP_Drinker#speechsprite)  
[Item](BP_Drinker#item)  

## Variables
[WantedItem](BP_Drinker#wanteditem)  
[WantsDrink](BP_Drinker#wantsdrink)  

## Functions

## Events  
[SetPatienceRate](BP_Drinker#setpatiencerate)  
[ReceiveDrink](BP_Drinker#receivedrink)  
[PayForDrink](BP_Drinker#payfordrink)  
[DrinkDrink](BP_Drinker#drinkdrink)  

## Components  
### Patience
A timeline component used to control the color of [SpeechSprite](BP_Drinker#speechsprite) and to dictate when a drinker leaves due to impatience.  

### SpeechSprite  
Paper sprite component used to indicate that a drinker wants a drink.  
Changes colour according to how much patience the drinker has left.  

### Item
Billboard component used to visually indicate held item of drinker.  

## Variables
### WantedItem  
Integer used to indicate the currently desired item of the drinker.  

### WantsDrink
Boolean used to indicate whether the drinker currently wants a new drink.  

## Functions

## Events  
### SetPatienceRate
Receives integer NumberOfEmptyGlasses.  
Increases play rate of [Patience](BP_Drinker#patience) according to integer received.  
* Play rate is set to 1 + (0.125 * NumberOfEmptyGlasses).  

### ReceiveDrink
Sets [WantsDrink](BP_Drinker#wantsdrink) to false.  
Sets [SpeechSprite](BP_Drinker#speechsprite) and its children to be invisible.  
Sets [Item](BP_Drinker#item) to be visible.  
Sets [Item's](BP_Drinker#item) sprite according to newly held item.  
Calls [PayForDrink](BP_Drinker#payfordrink).  
Calls [DrinkDrink](BP_Drinker#drinkdrink).  
Sets [HeldDrinkID](BP_Drinker#helddrinkid) to [WantedItem](BP_Drinker#wanteditem).  
Sets [WantedItem](BP_Drinker#wanteditem) to -1.  

### PayForDrink  
Receives integer DrinkID.  


### DrinkDrink  