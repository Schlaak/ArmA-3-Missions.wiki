This page is used to describe functions used within the frameworks of both scenarios.

***
## Ir0n


***

## Schlaak


### fn_FireEffects.sqf

generates medium sized fires or smoke on designated objects. No damagedealing.
params ["_OBJ","_Type","_dieOut","_burntime"]; {[_x , true , false , 0] call Schlaakfireeffects} foreach (synchronizedObjects Brandlogic);

### fn_FireEffects2.sqf

Generates large ambiente fires without damagedealers.
params ["_OBJ","_Type","_dieOut","_burntime"]; {[_x , true , false , 0] call Schlaakfireeffects2} foreach (synchronizedObjects Brandlogic2);

### fn_Schlaaksay.sqf 

Save way for multiplayer sounds.... can´t memorize shit. [player,"9liner",50] call SchlaakMPsay;