## TopDownCharacter
### Components
[InteractSphere](Programming#interactsphere)
### Variables
### Events
[InputAction Interact](Programming#inputaction-interact)  
[InteractSpreadCheck](Programming#interactspreadcheck)  
[InteractSuccess](Programming#interactsuccess)  
[InteractWithObject](Programming#interactwithobject)  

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
Called automatically by [InputAction Interact](Programming#inputaction-interact) and [InteractSpreadCheck](Programming#interactspreadcheck) when an object is hit by line trace.  
Checks that the object hit is overlapped by [InteractSphere](Programming#interactsphere).  
If the object hit is overlapped by InteractSphere, then the object is passed to the [InteractWithObject](Programming#interactwithobject) event.  
If the object hit is not overlapped by InteractSphere, then the object is outside of the player character's influence.  

### InteractWithObject
Called automatically by [InteractSuccess](Programming#interactsuccess).  
Passes the name of the hit object through a switch.  
If the name of the object matches a valid name in the switch then the corresponding execution path is followed.