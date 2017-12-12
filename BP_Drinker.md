## Components
[Patience](BP_Drinker#patience)  
[SpeechSprite](BP_Drinker#speechsprite)  

## Variables

## Functions

## Events  
[SetPatienceRate](BP_Drinker#setpatiencerate)  

## Components  
### Patience
A timeline component used to control the color of [SpeechSprite](BP_Drinker#speechsprite) and to dictate when a drinker leaves due to impatience.  

### SpeechSprite  
Paper sprite component used to indicate that a drinker wants a drink.  
Changes colour according to how much patience the drinker has left.  

## Variables

## Functions

## Events  
### SetPatienceRate
Receives integer NumberOfEmptyGlasses.  
Increases play rate of [Patience](BP_Drinker#patience) according to integer received.  
* Play rate is set to 1 + (0.125 * NumberOfEmptyGlasses).  