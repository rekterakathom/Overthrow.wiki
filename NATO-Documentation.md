NATO faction

This is an explanation of fn_factionNATO.sqf and how it works.

Every 10 seconds the main loop gets run. At the start of every loop, there are several variables that carry over: 

`_abandoned` contains a list of towns to ignore, essentially. These are the towns that you control

`_resources` is the main component in the way NATO operates. These are gained over time and expended when NATO does stuff.
 
`_diff` unknown 

`_nextTurn` unknown 

`_count` gets increased by 1 with every loop (so +1 every 10 seconds) 

`_lastMin` unknown 

`_lastSched` unknown