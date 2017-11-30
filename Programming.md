## TopDownCharacter
### Components
[InteractSphere](Programming#interactsphere)
### Variables
### Events
[InputAction Interact](Programming#inputaction-interact)  
[InteractSpreadCheck](Programming#interactspreadcheck)  
[InteractSuccess](Programming#interactsuccess)  

### InteractSphere
A sphere collision component used to validate if interactive objects are within a specified distance of the player.  

### InputAction Interact
Mapped to [space] and [face down].  
Performs a line trace in the direction the player character is facing.  
* If an object is hit, then the hit object is passed to the [InteractSuccess](Programming#interactsuccess) event.  
* If an object is not hit, then the [InteractSpreadCheck](Programming#interactspreadcheck) event is called.

### InteractSpreadCheck
Called automatically by [InputAction Interact](Programming#inputaction-interact) when an object is not hit.  
Performs two line traces with a spread of 30° in the direction the player character is facing.  
* If an object is hit, then the hit object is passed to the [InteractSuccess](Programming#interactsuccess) event.  
* If an object is not hit, then there is no object for the player to interact with.

### InteractSuccess