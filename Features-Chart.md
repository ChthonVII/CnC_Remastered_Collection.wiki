All features are configurable via the INI file. See the Settings Chart for details.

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