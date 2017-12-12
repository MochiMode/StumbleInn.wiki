## Components
[Doors](BP_Entrance#doors)

## Variables
[MinCustomerSpawnDelay](BP_Entrance#mincustomerspawndelay)  
[MaxCustomerSpawnDelay](BP_Entrance#maxcustomerspawndelay)  
[GameEnded](BP_Entrance#gameended)  
[SkipValidityCheck](BP_Entrance#skipvaliditycheck)  

## Events
[SpawnCustomer](BP_Entrance#spawncustomer)  
[RandomDelayThenSpawn](BP_Entrance#randomdelaythenspawn)  
[CheckForEmptyTables](BP_Entrance#checkforemptytables)  

## Components
### Doors
Static mesh component used to visually represent doors.  

## Variables
### MinCustomerSpawnDelay
Float value used to determine minimum time between [BP_Drinker](BP_Drinker) spawns.  
Default value is 3.  

### MaxCustomerSpawnDelay
Float value used to determine maximum time between [BP_Drinker](BP_Drinker) spawns.  
Default value is 4.  

### GameEnded
Boolean used to check whether a round is in progress.  

### SkipValidityCheck
Boolean used to skip [BP_Drinkers](BP_Drinker) checking to see if they can walk BP_Entrance as an exit.  

## Events
### SpawnCustomer
Spawns a [BP_Drinker](BP_Drinker) at the location of BP_Entrance.  

### RandomDelayThenSpawn
Executes a random delay between [MinCustomerSpawnDelay](BP_Entrance#mincustomerspawndelay) and [MaxCustomerSpawnDelay](BP_Entrance#maxcustomerspawndelay) in length.  
If [GameEnded](BP_Entrance#gameended) is false:  
* Calls [CheckForEmptyTables](BP_Entrance#checkforemptytables).  

### CheckForEmptyTables
Gets all instances of [BP_Table](BP_Table).  
Checks [NumberAtTable](BP_Table#numberattable) for each [BP_Table](BP_Table).  
If a table instance has less than 3 sat at the table:  
* Calls [SpawnCustomer](BP_Entrance#spawncustomer).  

If no table instance has less than 3 sat at the table:  
* Calls [RandomDelayThenSpawn](BP_Entrance#randomdelaythenspawn).  