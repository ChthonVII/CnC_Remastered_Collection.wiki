The features chart lists the features and describes what they do. The settings chart explains the use of each setting in the INI file.

## Feature Chart
| Feature | In TD Mod Since Version | In RA Mod Since Version | Description |
| --- | :---: | :---: | --- |
| A* Pathing | 1.3 | 1.4 | Units use the superior A* pathfinding algorithm instead of CnC's default "crash and turn" algorithm. |
| Infantry Tiberium Aversion | 1.4 | - | Infantry (except chem soldiers) will avoid walking through tiberium if a reasonable detour is available. Requires A* Pathing to be enabled. |
| Suspend Building Repairs | 1.3 | 1.4 | Building repairs are suspended, rather than canceled entirely, for insufficient funds. |
| Rally Points | 1.3 | 1.4 | Rally points can be set for unit-producing buildings. Click to set a rally point at a location. Use [Alt]+Click to set a rally point on a unit or building. |
| Harvester Queue Jumping | 1.3 | 1.4 | Harvesters will cut in line rather than waiting when they are closer to the refinery than the other harvester. (Can be enabled/disabled independently of Harvester Load Balancing or Harvester Optimization and works in tandem with either, or with the vanilla harvester behavior.) |
| Harvester Load Balancing | 1.3 | 1.4 | Restores the "load balancing" refinery selection behavior added in the official Sept. 16 patch, and removed in the official Sept. 24 hotfix patch. (If both Harvester Load Balancing and Harvester Optimization are enabled, Harvester Load Balancing will be automatically disabled. Harvester Optimization is strongly recommended as the superior choice.) |
| Harvester Optimization | 1.3 | 1.4 | Harvesters will select the nearest refinery, while pretending that the distance to each refinery is increased for each other harvester already bound for that refinery. Results in good load balancing, but without harvesters driving to very distant refineries. See the Settings Chart for further details. (If both Harvester Load Balancing and Harvester Optimization are enabled, Harvester Load Balancing will be automatically disabled. Harvester Optimization is strongly recommended as the superior choice.) |
| Harvester Self-Repair | 1.3 | - | Harvesters will slowly regain hp up to 50%. (This is already a vanilla RA feature.) |
| Disable Commando Airstrikes | 1.3 | - | Prevents the computer from using airstrikes until the player has a base. |
| Commando/Tanya Guard | 1.3 | 1.4 | Commandos/Tanya will attack things while in guard mode. |
| Safe Sabotage | 1.3 | 1.4 | Buildings destroyed with C4 never spawn surviving infantry. |
| Instant Capture | - | 1.4 | Engineers always capture buildings, regardless of the building's health. (This is already vanilla TD behavior.)  |
| Attack-Move | 1.3 | 1.4 | Use [Shift]+Click to issue an attack-move order. Units will move to the destination while stopping to fight foes encountered along their path. Aircraft will return to base after running out of ammo or reaching the destination. Boats (except the normal submarine) will attack briefly, then resume movement. Surface boats will not alter course to chase their targets. (Attack-move code was entirely rewritten in v1.4.) |
| Smarter Aircraft | 1.3* | 1.4 | Aircraft given an attack or attack-move order will ignore the order if they have no ammo. (This behavior was present in v1.3, but lacked a setting to control it in the INI file.) |
| Configurable Build Distance | 1.3 | 1.4 | Controls the maximum allowable gap between buildings, allowing a TD-style no-space, or an RA-style 1-space, or larger gaps if you like. |
| Tiberium/Ore Growth Scale | 1.3 | 1.4 | Applies a multiplier to tiberium/ore growth rate. |
| TS/RA2-style Wall Building | 1.3 | 1.4 | Automatically builds wall pieces in the intervening spaces when a wall piece is constructed in line with a nearby piece of the same type. Hold [Ctrl] when placing a wall piece to disable this behavior. (Note: This feature is not compatible with LAN multiplayer. A total rework of this feature is planned to fix it.) |
| Configurable Silo/Refinery Capacity | - | 1.4 | Increases (or decreases) the amount of ore silos and refineries can hold. |


## Settings Chart
The settings file for Tiberian Down is "My Documents\CnCRemastered\Mods\Tiberian_Dawn\CFEPatchRedux\CFEPATCHREDUX.INI". The settings file for Red Alert is "My Documents\CnCRemastered\Mods\Red_Alert\CFEPatchRedux\CFEPATCHREDUX_RA.INI". The settings file will be created when you run the mod for the first time.
| Setting Name | Feature Affected | Which Game? | Legal Values | Default Value | Effect |
| --- | --- | --- | --- | --- | --- |
| ASTAR_PATHING | A* Pathing | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| INFANTRY_TIBERIUM_AVERSION | Infantry Tiberium Aversion | TD | non-negative integers | 2 | The number of extra cell units infantry will walk to avoid avoid one cell of tiberium. (Set to 0 to disable Infantry Tiberium Aversion.) No effect if ASTAR_PATHING == 0. |
| OOM_REPAIR | Suspend Building Repairs | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| RALLY_POINTS | Rally Points | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| HARVY_QUEUE_JUMP | Harvester Queue Jumping | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| QUEUE_JUMP_CUTOFF | Harvester Queue Jumping | both | non-negative integers | 4 | If a harvester is closer to its target refinery than this distance (in cell units), other harvesters won't cut in front of it. No effect if HARVY_QUEUE_JUMP == 0. |
| HARVY_LOAD_BALANCING | Harvester Load Balancing | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable; No effect if HARVY_OPTIMIZE == 1. |
| HARVY_OPTIMIZE | Harvester Optimization | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| HARVY_OPTIMIZE_ UNLOAD_WAIT_WEIGHT | Harvester Optimization | both | non-negative integers | 13 in TD; 6 in RA | Specifies the size of the ficticious distance increase (in cell units) per other harvester already bound for a given refinery. The theoretical optimum is one half the distance a harvester can travel (in cell units) during the time it takes another harvester to unload. No effect if HARVY_OPTIMIZE == 0. |
| HARVY_OPTIMIZE_ THRASHING_CUTOFF | Harvester Optimization | both | non-negative integers | 5 | If a harvester is closer to a refinery than this distance (in cell units), a multiplier is applied to the distance increase per other harvester in order to prevent thrashing (driving back and forth repeatedly as refineries alternate which is slightly less congested). No effect if HARVY_OPTIMIZE == 0. |
| HARVY_OPTIMIZE_ THRASHING_NUMERATOR | Harvester Optimization | both | non-negative integers | 2 | HARVY_OPTIMIZE_THRASHING_NUMERATOR and HARVY_OPTIMIZE_THRASHING_DENOMINATOR together specify a fraction that is the anti-thrashing multiplier. Sane values for the fraction are between 0 (always stick to current refinery) and 1 (no anti-thrashing effect). No effect if HARVY_OPTIMIZE == 0. |
| HARVY_OPTIMIZE_ THRASHING_DENOMINATOR | Harvester Optimization | both | positive integers | 3 | See above. |
| HARVY_OPTIMIZE_ COMMUNALISM_NUMERATOR | Harvester Optimization | both | non-negative integers | 9 | HARVY_OPTIMIZE_COMMUNALISM_NUMERATOR and HARVY_OPTIMIZE_COMMUNALISM_DENOMINATOR together specify a fraction used as a "communalism multiplier." HARVY_OPTIMIZE_UNLOAD_WAIT_WEIGHT multiplied by the communalism multiplier yields a "communalism cutoff." If a harvester is closer (in cell units) to a refinery than another harvester bound for that refinery by a margin greater than the communalism cutoff, then it will ignore that other harvester for purposes of choosing a refinery. If the fraction is set to 0, a harvester will always choose the best refinery for itself, even if that means making other harvesters wait longer and hurting overall efficiency. If set to a very large value, like 10000, harvesters will always be mindful of other harvesters. The default is 2.25, which means roughly "you can ignore other harvesters if you can unload and get out of the way before they arrive." No effect if HARVY_OPTIMIZE == 0. |
| HARVY_OPTIMIZE_ COMMUNALISM_DENOMINATOR | Harvester Optimization | both | positive integers | 4 | See above. |
| HARVY_SELF_REPAIR | Harvester Self-Repair | TD | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| DISABLE_COMMANDO_AIRSTRIKES | Disable Commando Airstrikes | TD | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| COMMANDO_GUARD | Commando/Tanya Guard | TD | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| TANYA_GUARD | Commando/Tanya Guard | RA | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| SAFE_SABOTAGE | Safe Sabotage | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| INSTANT_CAPTURE | Instant Capture | RA | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| ATTACK_MOVE | Attack-Move | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| SMARTER_AIRCRAFT | Smarter Aircraft | both | 0 or 1 | 1 | 0 = Disable; 1 = Enable |
| BUILDING_GAP | Configurable Build Distance | TD | integers 1 through 10 | 2 | Maximum allowable distance (in cell units) between adjacent buildings. 1 means no gap allowed. 2 means a gap of one cell is allowed. And so on. The default is 2, which brings RA-like behavior to TD. |
| BUILDING_GAP_OFFSET | Configurable Build Distance | RA | integers | 0 | This value is added to (or subtracted from) the vanilla allowable distance (in cell units) between adjacent buildings. Some buildings in vanilla RA (e.g., base defenses) have a larger allowable gap than others. For most buildings: -1 means no gap allowed. 0 means a gap of one cell is allowed. 1 means a gap of two cells is allowed And so on. The default is 0, which is the same as vanilla RA. |
| TIB_GROWTH_SCALE | Tiberium/Ore Growth Scale | TD | positive integers | 1 | Multiplier applied to tiberium growth rate. The default is 1, which is the same as vanilla TD. |
| ORE_GROWTH_SCALE | Tiberium/Ore Growth Scale | RA | positive integers | 1 | Multiplier applied to ore growth rate. The default is 1, which is the same as vanilla RA. |
| WALL_BUILD_LENGTH | TS/RA2-style Wall Building | both | integers 1 through 10 | 5 | Set to 1 for vanilla wall building behavior. Set to greater than 1 to enable Tiberian Sun/Red Alert 2 style wall building with max length specified. |
| WALLS_HAVE_FULL_COST | TS/RA2-style Wall Building | both | 0 or 1 | 1 | 0 = Automatically built wall pieces are free, but walls refund no money when sold; 1 = You are charged full price for automatically built wall pieces, and walls can be sold for the normal refund. |
| ORE_CAPACITY_OFFSET | Configurable Silo/Refinery Capacity | RA | integers | 0 | This amount is added to (or subtracted from) the vanilla silo/refinery storage capacities.  The default is 0, which is the same as vanilla RA. |