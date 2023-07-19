A quick guide to what source files contain what details - useful when source diving to work out how to do something.

## lua/core

* aitk.lua - _defines the in game AI logic_
* common.lua - _core common code, includes the code that defines terminals, damage, etc_
* generator.lua - _list of imports of the core generator files_
* mod.lua - _defines weapon and armor mods application and dismantling_
* quest.lua - _code for generating the quests, e.g. the items and their associated emails, and level events as randomised for each seed_
* text.lua - _common text substitution code as used for the generated terminal emails_
* utility.lua - _utility functions_
* world.lua - _methods used by the world definitions used to create the worlds used for the main game, and the modified versions used in trials._

## lua/jh
_Just lists all the other files that need to be imported_
* gfx.lua
* main.lua
* sound.lua

### lua/jh/data
* badge.lua - _defines the badges_
* cell.lua - _defines properties of specific tiles, e.g. elevators_
* challenges.lua - _defines all the challenges_
* common.lua - _defines a hodge podge of different things. Enemy AI and which enemies will infight. Damage type properties. Certain special pick ups e.g. The frozen heart. Smoke type effects. The basic code for how uniques earn XP and level._
* difficulty.lua - _defines the different difficulty modes_
* event.lua - _defines level events, e.g. Infestation_
* generator.lua - _defines map generation code_
* gtk.lua - _core functions, not entirely sure?_
* help.lua - _defines the help menu_
* klass.lua - _defines the three different playable classes, and their active abilities_
* leveltk.lua - _defines functions used for level effects, like revealing all enemy locations at terminals_
* medal.lua - _defines the medals_
* rank.lua -_defines the player ranks, and what they unlock_
* trait.lua - _defines the different traits_
* translations.lua - _defines the ASCII mode characters for enemies, scenery, etc_
* uitk.lua _code for displaying certain UI events and messages"

### lua/jh/data/entities
_Defines all the enemies. Fileames are mostly self explanatory_
* ancient.lua
* boss.lua
* cboss.lua
* cri_bot.lua
* cri_marine.lua
* cryomancer.lua
* drone.lua
* exalted.lua
* fiend.lua
* guardian.lua
* kerberos.lua
* medusa.lua
* player.lua
* ravager.lua
* reaver.lua
* security.lua
* security_bot.lua
* sentinel.lua
* sentry_bot.lua
* summoner.lua
* tank_mech.lua
* turret.lua
* warlock.lua

### lua/jh/data/env
_Defines all the scenery objects e.g. forklifts that can be used to decorate levels. Filenames are self explanatory_
* advert.lua
* barrel.lua
* blood.lua
* cargo.lua
* chair.lua
* crate.lua
* dante.lua
* desk.lua
* dropship.lua
* elevator.lua
* forklift.lua
* grate.lua
* lootbox.lua
* plant.lua
* portal.lua
* spikes.lua
* station.lua
* terminal.lua
* top_vent.lua
* vending.lua

### lua/jh/gfx/generators
_Level generation logic. Filenames are self explanatory for what they apply to_
* beyond.lua
* beyond_tilesets.lua
* bsp_rooms.lua
* callisto.lua
* civilian_tilesets.lua
* dante.lua
* dante_tilesets.lua
* europa.lua
* europa_tilesets.lua
* industrial_tilesets.lua
* io.lua
* io_tilesets.lua

### lua/jh/gfx/generators/prefabs
_Prefabricated room components to be included in level generation_
* 13x13.lua
* 13x9.lua
* 9x7.lua

### lua/jh/data/items
_Where all the non weapon items are defined, including the exotic and legendary versions_
* ammo.lua
* amp.lua
* armor.lua
* grenade.lua
* head.lua
* kit.lua
* mod.lua
* relic.lua
* riot_shield.lua

### lua/jh/data/levels
_Contains the definitions of the fixed level layout, level specific commands, enemies available for that level type, level generation options, music which plays, etc. Self explanatory filenames_
* beyond_arena.lua
* beyond_crucible.lua
* beyond_intro.lua
* beyond_limbo.lua
* beyond_percipice.lua
* callisto/callisto.lua
* callisto/callisto_industrial_tilesets.lua
* callisto/mimir/mimir.lua
* callisto/mimir/mimir_central.lua
* callisto/mimir/mimir_common.lua
* callisto/mimir/mimir_tilesets.lua
* callisto/mines/mines.lua.fail
* callisto/mines/mines_anomaly.lua.fail
* callisto/mines/mines_common.lua.fail
* callisto/mines/mines_tilesets.lua
* callisto/rift/rift.lua
* callisto/rift/rift_common.lua
* callisto/rift/rift_crevice.lua
* callisto/rift/rift_tilesets.lua
* callisto/valhalla/valhalla.lua
* callisto/valhalla/valhalla_command.lua
* callisto/valhalla/valhalla_tilesets.lua
* callisto.lua
* callisto_docks.lua
* callisto_hub.lua
* callisto_intro.lua
* callisto_military.lua
* callisto_spaceport.lua
* cot/cot.lua.fail
* cot/cot_common.lua.fail
* cot/cot_tilesets.lua.fail
* dante_altar.lua
* dante_inferno.lua
* dante_intro.lua
* dante_percipice.lua
* europa/asterius/asterius.lua
* europa/asterius/asterius_breach.lua
* europa/asterius/asterius_common.lua
* europa/asterius/asterius_tilesets.lua
* europa/conamara/conamara.lua
* europa/conamara/conamara_common.lua
* europa/conamara/conamara_containment.lua
* europa/conamara/conamara_tilesets.lua
* europa/dig_zone/dig_zone.lua
* europa/dig_zone/dig_zone_common.lua
* europa/dig_zone/dig_zone_tilesets.lua
* europa/dig_zone/dig_zone_tyre.lua
* europa/europa.lua
* europa/europa_civilian.lua
* europa/europa_concourse.lua
* europa/europa_ice.lua
* europa/europa_industrial.lua
* europa/europa_intro.lua
* europa/europa_pit.lua
* europa/europa_refueling.lua
* europa/ruins/ruins.lua
* europa/ruins/ruins_common.lua
* europa/ruins/ruins_temple.lua
* europa/ruins/ruins_tilesets.lua
* europa.lua
* europa_central_dig.lua
* io/blacksite/blacksite.lua
* io/blacksite/blacksite_common.lua
* io/blacksite/blacksite_tilesets.lua
* io/blacksite/blacksite_vaults.lua
* io/cri_labs/cri_labs.lua
* io/cri_labs/cri_labs_armory.lua
* io/cri_labs/cri_labs_common.lua
* io/cri_labs/cri_labs_tilesets.lua
* io/halls/halls.lua
* io/halls/halls_cathedral.lua
* io/halls/halls_common.lua
* io/halls/halls_tilesets.lua
* io/io.lua
* io/io_common.lua
* io/io_deep.lua
* io/io_gateway.lua
* io/io_industrial.lua
* io/io_intro.lua
* io/io_lock.lua
* io/io_nexus.lua
* io/io_warehouse.lua
* io/mephitic/mephitic.lua
* io/mephitic/mephitic_common.lua
* io/mephitic/mephitic_hollow.lua
* io/mephitic/mephitic_tilesets.lua
* io.lua
* tutorial.lua

### lua/jh/data/plot
_Contains the text for all the in game messages, planet story text, email templates_
* branch_lock.lua _Email text specifically for locked elevators_
* common.lua
* flavor.lua _Flavour email text_
* info.lua _Emails hinting at items, stations, etc text_
* names.lua _The names used for the random names in the emails_
* short.lua _More different email text??_

### lua/jh/data/weapons
_Where the weapons and weapon perks are defined. Names are self explanatory_
* auto.lua
* chaingun.lua
* launcher.lua
* manufacturer.lua
* melee.lua
* perk.lua
* pistol.lua
* revolver.lua
* saw.lua
* semi.lua
* shotgun.lua
* smg.lua
* weapon_perks.lua

### lua/jh/data/worlds
* jh.lua - _the default world definition for a normal game_
* jh_demo.lua - _the demo world definition_
* trial_arena.lua - _Contains all the details needed for the Arena trial_ 
* trial_endless.lua - _Contains all the details needed for the Endless trial_ 
* trial_haste.lua - _Contains all the details needed for the Haste trial_ 
* trial_pure.lua - _Contains all the details needed for the Purity trial_ 
* trial_royal.lua - _Contains all the details needed for the Royal trial_ 
* tutorial.lua - _the tutorial definition_

### ### lua/jh/gfx 
_The files here are responsible for registering the models, poses, animations and timings for the in game models and animations. File names are self explanatory generally_
* common.lua
* entities/ancient.lua
* entities/boss.lua
* entities/cboss.lua
* entities/cri_bot.lua
* entities/cri_marine.lua
* entities/cryomancer.lua
* entities/drone.lua
* entities/fiend.lua
* entities/guardian.lua
* entities/human.lua
* entities/kerberos.lua
* entities/medusa.lua
* entities/player.lua
* entities/ravager.lua
* entities/reaver.lua
* entities/security.lua
* entities/security_bot.lua
* entities/sentinel.lua
* entities/sentry_bot.lua
* entities/summoner.lua
* entities/tank_mech.lua
* entities/turret.lua
* entities/warlock.lua
* env/advert.lua
* env/barrel.lua
* env/blood.lua
* env/cargo.lua
* env/chair.lua
* env/crate.lua
* env/dante.lua
* env/desk.lua
* env/dropship.lua
* env/elevator.lua
* env/forklift.lua
* env/grate.lua
* env/locker.lua
* env/lootbox.lua
* env/plant.lua
* env/portal.lua
* env/station.lua
* env/switch.lua
* env/terminal.lua
* env/top_vent.lua
* env/vending.lua
* items/ammo.lua
* items/amp.lua
* items/armor.lua
* items/grenade.lua
* items/head.lua
* items/kit.lua
* items/mod.lua
* items/relic.lua
* items/riot_shield.lua
* levels/callisto/mimir.lua
* levels/callisto/mines.lua.fail
* levels/callisto/rift.lua
* levels/callisto/valhalla.lua
* levels/callisto.lua
* levels/cot.lua.fail
* levels/europa/asterius.lua
* levels/europa/conamara.lua
* levels/europa/dig_zone.lua
* levels/europa/ruins.lua
* levels/europa.lua
* levels/io/blacksite.lua
* levels/io/cri_labs.lua
* levels/io/halls.lua
* levels/io/mephitic.lua
* levels/io.lua
* tilesets/common.lua
* tilesets/ts01/ts01.lua
* tilesets/ts01/ts01_A.lua
* tilesets/ts01/ts01_B.lua
* tilesets/ts01/ts01_C.lua
* tilesets/ts01/ts01_D.lua
* tilesets/ts02/ts02.lua
* tilesets/ts02/ts02_A.lua
* tilesets/ts02/ts02_B.lua
* tilesets/ts02/ts02_C.lua
* tilesets/ts03/ts03.lua
* tilesets/ts03/ts03_A.lua
* tilesets/ts03/ts03_B.lua
* tilesets/ts03/ts03_C.lua
* tilesets/ts03/ts03_D.lua
* tilesets/ts04/ts04.lua
* tilesets/ts04/ts04_A.lua
* tilesets/ts04/ts04_B.lua
* tilesets/ts04/ts04_C.lua
* tilesets/ts04/ts04_D.lua
* tilesets/ts05/ts05.lua
* tilesets/ts05/ts05_A.lua
* tilesets/ts05/ts05_B.lua
* tilesets/ts05/ts05_C.lua
* tilesets/ts05/ts05_E.lua
* tilesets/ts06/ts06.lua
* tilesets/ts06/ts06_A.lua
* tilesets/ts06/ts06_B.lua
* tilesets/ts06/ts06_C.lua
* tilesets/ts06/ts06_D.lua
* tilesets/ts06/ts06_F.lua
* tilesets/ts07/ts07.lua
* tilesets/ts07/ts07_A.lua
* tilesets/ts07/ts07_B.lua
* tilesets/ts07/ts07_C.lua
* tilesets/ts08/ts08.lua
* tilesets/ts08/ts08_A.lua
* tilesets/ts08/ts08_B.lua
* tilesets/ts08/ts08_C.lua
* tilesets/ts08/ts08_D.lua
* tilesets/ts09/ts09.lua
* tilesets/ts09/ts09_A.lua
* tilesets/ts09/ts09_B.lua
* tilesets/ts09/ts09_C.lua
* tilesets/ts09/ts09_D.lua
* tilesets/ts09/ts09_E.lua
* tilesets/ts09/ts09_F.lua
* tilesets/ts10/ts10.lua
* tilesets/ts10/ts10_A.lua
* tilesets/ts10/ts10_B.lua
* tilesets/tsX/tsX.lua
* tilesets/tsX/tsX_A.lua
* weapons/auto.lua
* weapons/chaingun.lua
* weapons/launcher.lua
* weapons/melee.lua
* weapons/pistol.lua
* weapons/revolver.lua
* weapons/saw.lua
* weapons/semi.lua
* weapons/shotgun.lua
* weapons/smg.lua

### lua/jh/sound
_The files here are responsible for registering the sound files for the various in game sounds. File names are self explanatory generally_
* ancient.lua
* boss.lua
* common.lua
* cri_bot.lua
* cri_marine.lua
* cryomancer.lua
* drone.lua
* fiend.lua
* guardian.lua
* kerberos.lua
* medusa.lua
* music_callisto.lua
* music_europa.lua
* music_io.lua
* player.lua
* ravager.lua
* reaver.lua
* security.lua
* security_bot.lua
* sentinel.lua
* sentry_bot.lua
* summoner.lua
* tank_mech.lua
* turret.lua
* voice.lua
* warlock.lua
* weapons.lua