# Scripts
This page is used to describe scripts used within all throughout the Missions / Framework.

## Ir0nsight
### bombrun.sqf
### drone_support.sqf
### flyby.sqf
### irn_library.sqf
### order_supply.sqf
### queue_supply.sqf
### stalkerFSM.sqf 

***

## Schlaak
### Counterattack.sqf

Spawns waves of predefined groups to advance on position.

_Dependencies: combatmodevehicle.sqf, defineTroops.sqf, surrenderflee.sqf_

### Postprocessing.sqf

Executed or included via initplayerlocal.sqf. Applies post processing effects. Todo: has te be parameterisized or smthng.

### Schlaak_vars.sqf


Defines global variables for the mission used by or for the scripts.
_correlates with: surrenderflee.sqf_

### ambienteflyby.sqf


Lets airvehicles do the ambiente flyby.
Todo: have to modularize the positions via synchronized objects

### antioffroad.sqf

Anti-Offroad script generates camshake while driving offroad and on non-even surfaces like gras, mud etc.

### burn.sqf



### combatmodevehicle.sqf

Lets mechanized infantry group vehicles drive at max-speed 17km/h, locks the vehicle and prevents the crew from ejection

### defineTroops.sqf

defines troops for various scripts

### dushman.sqf

equips given unit with dushman outfits randomly chosen.

### garrison.sqf

To use upon init etc. generates 0 to X groups to garrison within area of 250meters

### introtext.sqf

spawns nice intro text to give da 80´s feeling

### kofferradio.sqf

radio to play some rock&roll tunes

### radio.sqf

spawns radio chatter on object

### rnd_shoteranim.sqf

lets unit do some random animation from shoters animation script

### sovietuniform.sqf

equips unit with soviet uniform m83 Butan camo

### surrenderflee.sqf

Units will flee or surrender & be eventually deleted, gives score for mercy & counts groups fleeing or retreating after retreat.

### talk.sqf

Lets Squadmembers talk random sentences.
Todo: condition !incombat