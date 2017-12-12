## Components
[EmptyGlassArray](BP_Table#emptyglassarray)  
[DrinkerArray](BP_Table#drinkerarray)  

## Variables
[NumberAtTable](BP_Table#numberattable)  

## Functions
[CheckCustomerOrder](BP_Table#checkcustomerorder)  

## Events
[ClearTable](BP_Table#cleartable)  

## Components
### EmptyGlassArray  
An array of billboard components that contains all empty glasses on the table.  

### DrinkerArray
An array of [BP_Drinkers](BP_Drinker) that contains all drinkers associated with the table.  

## Variables
### NumberAtTable
Integer used to indicate how many [BP_Drinkers](BP_Drinker) are sat at the table.  

## Functions
### CheckCustomerOrder  
Called automatically by [TopDownCharacter's](TopDownCharacter) [InteractWithObject](TopDownCharacter#interactwithobject).  
Receives integer DrinkID.  
Checks [WantedItem](BP_Drinker#wanteditem) of all [BP_Drinkers](BP_Drinker) in [DrinkerArray](BP_Table#drinkerarray).  
If the wanted item integer matches the received drink ID integer:
* [ReceiveDrink](BP_Drinker#receivedrink) is called in the [BP_Drinker](BP_Drinker).  
* Function returns Successful boolean as true.  

If there are no matches with the received drink ID integer:  
* Function returns Successful boolean as false.  

## Events
### ClearTable
Destroys all billboard components in [EmptyGlassArray](BP_Table#emptyglassarray).  
Clears [EmptyGlassArray](BP_Table#emptyglassarray).  
Calls [SetPatienceRate](BP_Drinker#setpatiencerate) for all [BP_Drinkers](BP_Drinker) in [DrinkerArray](BP_Table#drinkerarray) with number of empty glasses set to 0.  
