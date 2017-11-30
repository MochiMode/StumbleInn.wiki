## TopDownCharacter
[InputAction Interact](Programming#inputaction-interact)  
[InteractSpreadCheck](Programming#interactspreadcheck)  
[InteractSuccess](Programming#interactsuccess)  

### InputAction Interact
Mapped to [space] and [face down].  
Performs a line trace in the direction the player character is facing.  
     If an object is hit, then the hit object is passed to the [InteractSuccess](Programming#interactsuccess) event.  
     If an object is not hit, then the [InteractSpreadCheck](Programming#interactspreadcheck) event is called.

### InteractSpreadCheck

### InteractSuccess