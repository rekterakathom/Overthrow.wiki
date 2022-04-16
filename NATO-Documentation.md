# NATO faction

This is an explanation of fn_factionNATO.sqf and how it works.


## Main loop

Every 10 seconds the main loop gets run. At the start of every loop, there are several variables that carry over: 

`_abandoned` contains a list of towns to ignore, essentially. These are the towns that you control

`_resources` is the main component in the way NATO operates. These are gained over time and expended when NATO does stuff.
 
`_diff` unknown 

`_nextTurn` unknown 

`_count` gets increased by 1 with every loop (so +1 every 10 seconds) 

`_lastMin` unknown 

`_lastSched` unknown

## NATO resource gain

Upon starting the mission, NATO will have 2000 resources and they can have a maximum of 2500.

NATO will get additional resources every loop, according to this formula:

`_resources = _resources + _gain + _resourceGain + ((round (_popControl * 0.01)) * _mul)`

`_resources` is the amount of resources NATO currently has

`_gain` is difficulty based: 0 on easy, 75 on medium and 150 on hard

`_resourceGain` is interesting. Every time a BLUFOR unit gets killed, 1 is added to `_resourceGain`. It gets reset every time NATO fails a QRF.

`_popControl` is the amount of population in resistance towns and cities.

`_mul` is also difficulty based. 15 on easy, 25 on medium and 50 on hard.
