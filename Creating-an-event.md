Here is an example of what should be included in the text file events found at "Assets/Resources/events.txt"

Each event is started with the tag EVENTNAME

Trigger requirements are optional but at least one is required to trigger the event.

Trigger requirements use the tags FOOD, SUSTAINABILITY and TIME.

They are then followed by the range that they will trigger within, the min value and then the max value.

The effects use the tags GROWTH_REDUCTION, MONEY_REDUCTION and SUSTAINABILITY_REDUCTION followed by a value.

The value can be positive or negative, with 0 being no effect.

All events should end in the tag END

**An event should be created as follows:**

`EVENTNAME`  
`name`  
`DESCRIPTION`  
`describe event`  
`FIRST_REQUIREMENT_TAG`  
`min value(float)`  
`max value(float)`  
`[OPTIONAL_SECOND_REQUIREMENT_TAG`  
`min value(float)`  
`max value(float)]`  
`[OPTIONAL_THIRD_REQUIREMENT_TAG`  
`min value(float)`  
`max value(float)]`  
`FIRST_EFFECT_TAG`  
`value(float)`  
`OPTIONAL_SECOND_EFFECT_TAG`  
`value(float)`  
`OPTIONAL_THIRD_EFFECT_TAG`  
`value(float)`  
`END`  

**An example event:**  
`EVENTNAME`  
`Tax`  
`DESCRIPTION`  
`You have been hit by tax`  
`FOOD`  
`0`  
`100`  
`SUSTAINABILLITY`  
`0`  
`200`  
`TIME`  
`100`  
`100`  
`GROWTH_REDUCTION`  
`0`  
`MONEY_REDUCTION`  
`-10`  
`SUSTAINABILLITY_REDUCTION`  
`0`  
`END`  