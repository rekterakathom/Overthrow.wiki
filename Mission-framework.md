**Mission framework**

Overthrow features a framework for developers to add new missions.

The first thing a custom mission needs is a file in the missions folder. Inside this file should, in minimum, be the mission array required by Overthrow. Let's use HVT as an example:

```
[
    // Title and description
    [_title,_description],

    // Position for marker
    _markerPos,
    {
        // Setup
        true
    },
    {
        // Failure condition
        false
    },
    {
        // Success condition
        params ["_base","_id"];
        _found = false;
        {
			if((_x select 0) isEqualTo _id) exitWith {_found = true};
		}foreach(OT_NATOhvts);

        !_found
    },
    {
        // On mission completion
    },

    // Additional parameters
    _params
];
```

Using this as a foundation, it is easy to add new missions to Overthrow. Remember to implement the mission so it is available to players through an NPC.

**NATO faction**

This is an explanation of fn_factionNATO.sqf and how it works.

Every 10 seconds the main loop gets run. At the start of every loop, there are several variables that carry over:
`_abandoned` contains a list of towns to ignore, essentially. These are the towns that you control
`_resources` is the main component in the way NATO operates. These are gained over time and expended when NATO does stuff.
`_diff` unknown
`_nextTurn` unknown
`_count` gets increased by 1 with every loop (so +1 every 10 seconds)
`_lastMin` unknown
`_lastSched` unknown