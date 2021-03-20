# Description
This is a description for the features and functions i implemented and how to set them up.

## Features:
### Point of Interest (PoI) System
### Wounded and fleeing simulation
### Eventhandlers
### Postprocessing
### Counterattack
### Garrison
### Anti-Offroad
### Burning objects
### Ambiente Flyby
### Typetext
### Squadchatter


## Parameters:
0. Schlaak_Playerside
1. Schlaak_Hostiles
2. Schlaak_Afghanmode
3. Schlaak_dietime
4. Schlaak_bodybagtime
5. Schlaak_bagremovaltime
6. Schlaak_allowSurrender
7. Schlaak_allowRetreat
8. Schlaak_allowWounded
9. Schlaak_surrenderTime
10. Schlaak_surrenderCapTime
11. PoI1 minimal distance
12. PoI1 maximal distance
13. PoI1 object distance
14. PoI2 minimal distance
15. PoI2 maximal distance
16. PoI2 object distance
17. PoI3 minimal distance
18. PoI3 maximal distance
19. PoI3 object distance

## Functions:
* FireEffects
spawns burning or smoke effects
* FireEffects2
spawns huge burning or smoke effects
* say
tiny function to execute sound globaly
* surrender
makes units surrender
* flee
makes units flee
* grpCompromised
wrapper to make groups flee or surrender when compromised
* Incap
function to simulate wounded
* Push2Arr
function to fill arrays
* attachsynchedObj
function to attach all synchronized objects