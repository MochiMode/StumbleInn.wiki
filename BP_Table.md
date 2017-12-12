## Components
[EmptyGlassArray](BP_Table#emptyglassarray)  
[DrinkerArray](BP_Table#drinkerarray)  

## Variables

## Functions

## Events
[ClearTable](BP_Table#cleartable)  

## Components
### EmptyGlassArray  
An array of billboard components that contains all empty glasses on the table.  

### DrinkerArray
An array of [BP_Drinkers](BP_Drinker) that contains all drinkers associated with the table.  

## Variables

## Functions

## Events
### ClearTable
Destroys all billboard components in [EmptyGlassArray](BP_Table#emptyglassarray).  
Clears [EmptyGlassArray](BP_Table#emptyglassarray).  
Calls [SetPatienceRate](BP_Drinker#setpatiencerate) for all [BP_Drinkers](BP_Drinker) in [DrinkerArray](BP_Table#drinkerarray) with number of empty glasses set to 0.  
