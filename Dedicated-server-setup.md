This page contains information on how to set up your dedicated server for Overthrow.

``server.cfg``
This is where basically everything happens. **If you wish to change the mission parameters, you need to do it here!**

```
persistent = 1;				//keeps world loaded if no players are online
skipLobby = 1;				//skips the lobby and autoassigns players to the first available slot

forcedDifficulty = "Custom"; //Forces the custom Difficulty in Profile.Arma3Profile

class Missions
{
   class OverthrowMPTanoa {	//both this line and template below must match the mission name
       template = "OverthrowMPTanoa.Tanoa";	
		class Params {		//Mission Paramaters can be set here, to be used when the mission loads
                       ace_medical_level = 1; //1 = Basic, 2 = Advanced
                       ot_enemy_faction = 0; // Check available values in the lobby parameters
                       ot_randomizeloadouts = 0; // 0 = Disabled, 1 = Enabled
                       ace_medical_blood_enabledFor = 1; //0 = None, 1 = Players only, 2 = All
                       ot_start_autoload = 0; //0 = Don't autoload, 1 = Autoload (will start new if theres no save)
                       ot_start_difficulty = 1; //0 = Easy, 1 = Normal, 2 = Hard (Only when autoload = 1)
                       ot_start_fasttravel = 1; //0 = Free, 1 = Costs, 2 = Disabled (Only when autoload = 1)
                       ot_start_fasttravelrules= 1; //0 = Open, 1 = No Weapons, 2 = No Weapons or Offensive Vehicles (Only when autoload = 1)
                       ot_showplayermarkers = 1; //0 = Don't show player markers on HUD, 1 = show
                       ot_showenemygroup = 1;  //0 = Don't show enemy groups on map, 1 = show
		};
   };
};
```

**Mission names**
```
OverthrowMpTanoa.Tanoa
OverthrowMpAltis.Altis
OverthrowMpMalden.Malden
OverthrowMpLivonia.Enoch
```

[**Faction values**](https://github.com/rekterakathom/Overthrow/blob/master/addons/overthrow_main/mission_component.hpp#L64)

This page only covers all necessary information for setting up a OT Community Edition server. More information can be found on the [Overthrow wiki](https://overthrow.fandom.com/wiki/Dedicated_Server_Setup#How_to_run_a_dedicated_server).