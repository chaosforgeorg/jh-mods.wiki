Callbacks are Lua functions that are automatically called by the engine when some conditions are met. They can also be manually called with:

    world:lua_callback( entity, "callback_name" )


Be careful: some callbacks for different kind of blueprints can the same name but differents arguments.

[CPIOD: this is very much a work in progress… It would be great to sort them by the type of blueprint they can be applied to]

# Vocabulary (should be moved to another page)

An entity is anything that exists in the ECS: weapons, enemies, levels, etc.

# Callback for all entities

## on_enter_level

Called when the entity enters a level (only useful for the player?)

    function ( self, entity )

Parameters:
- entity: ?

## on_create

Called when the entity is created. Used to initialize the entity.

    function( self )

# Callback on beings

## on_load

Called when?

    function ( self )

## on_receive_damage

Called when the being receives damage

     function ( self, source, weapon, amount )

Parameters:
- source: the unit that deals the damage?
- weapon: origin of the damage
- amount: health lost

## on_activate

Called when an action is performed on the being? (like hacking for bots)

    function( self, who, level, param )

Parameters:
- who: who does the action
- level: current level
- param: ?

## on_post_command

Called after the being chose its action

    function ( self, actor, cmt, weapon, time )

Parameters:
- actor: target?
- cmt: ?
- weapon: ?
- time: ?

## on_pickup

Called when the being picks up something

    function( self, what )

Parameters:
- what: what is picked up

## on_spot

Called when the units see something for the first time

    function( self, what )

Parameters:
- what: what is seen

## on_action

Called when the entity can act

    function ( self, entity, time_passed, last )

Parameters:
- time_passed: in-game time since the last call
- entity: the entity this object is attached to
- last: ?

## on_die

Called when the entity dies

    function( self, killer, current, weapon )

Parameters:
- killer: the killer of the entity
- current: ?
- weapon: the killing weapon

## on_move

Called when the unit moves

    function ( self, entity )

Parameters:
- entity: ?

# Callback on beings with AI

## on_attacked

Called when the entity is attacked

    on_attacked = "aitk.on_attacked",

## on_action

Called when the entity can act

    on_action   = "aitk.standard_ai",

## on_noise

Called when the entity hears a noise

    on_noise    = "aitk.on_noise",

# Callbacks for armor



# Callbacks for weapon perks

## on_attach

Called when the perk is attached to something

    function( self, parent )

Parameters:
- parent: what it’s attached to

## on_detach

Called when the perk is detached from something

    function( self, parent )

Parameters:
- parent: what it’s detached from

## on_aim

Called when the user (the player) aims

    function ( self, entity, target, weapon )

Parameters:
- entity: the user
- target: the targeted being
- weapon: the weapon the perk is on (?)

## on_level_up

Called when a unique level up. 

    function ( self, item )

Parameters:
- item: ?

## on_rearm

Called when?

    function( self, entity, weapon )

Parameters:
- entity: ?
- weapon: weapon the perk is attached to

## on_kill

Called when the weapon kills something

    function ( self, entity, target, weapon, gibbed, coord )

Parameters:
- entity: killer
- target: killed
- weapon: weapon the perk is attached to
- gibbed: boolean
- coord: of the killed?

## on_damage

# Callbacks for weapons

    function ( unused, weapon, who, amount, source )

Parameters:
...

## on_holster

Called when the weapon is swapped out?

    function(self)

## on_activate

Called when the weapon is equiped?

    function( self, entity )

Parameters:
- entity: the entity that uses the weapon

## on_damage

Called when it deals damage

    function ( weapon, who, amount, source )

Parameters:
- who: the entity that is damaged
- amount: the amount of health dealt
- source: ?

## on_area_damage

Called when it deals damage over an area

    function ( self, level, c, damage, distance )

## on_activate

Called when?

    function( self, entity )

Parameters:
- entity: what received the damage

## on_timer

Unclear when it’s called

    function ( self, first )

Parameters:
- first: ?

# Callbacks that need to be sorted...

## on_activate

"Action" button is used (?)

Applies to: entities (incl. menus in terminal)

    function( self, who, level, param, id )

## on_activate_other

## on_activate_valve

## on_adrenaline

## on_aim

Applies to: entities

    function ( self, entity, target, weapon )

## on_apply_damage

## on_attach


## on_bot_disable

## on_bot_hack

## on_break_stealth

## on_callback

## on_claim_fiends

## on_cleared

Called when the level is cleared (when the level title turns blue)

Applies to: events, …

    function ( self, level )

## on_collide

## on_create_entity

## on_create_player

## on_critical

## on_damage

## on_detach

## on_die

## on_dropped

## on_end

## on_enter

## on_enter_level

Applies to: events, …

Events:
    function ( self, level, entity, reenter )

Entity:
    function ( self, entity, reenter )

## on_entity

## on_exit

## on_finish

## on_fire

## on_heart

## on_hit

## on_holster

## on_incoming_damage

## on_init

## on_junk

## on_kill

## on_level_up

## on_load

## on_lootbox_open

## on_mortem

## on_move

## on_next


## on_picked_up

## on_pickup

## on_portal

## on_post_command

## on_pre_command

## on_pre_move

## on_proximity

## on_rearm

## on_receive_damage

## on_red_unlock

## on_resource_power

## on_setup

## on_shell_close

## on_shell_open

## on_shot

## on_smoke_screen

## on_spot

## on_station_activate

## on_stats

## on_stealth

## on_switch

## on_terminal_activate

## on_terminal_refresh

## on_tick

## on_unique

## on_update

## on_use

## on_wait

## on_wave_clear

## can_bleed

## can_burn

## can_drop

## can_fail

## can_pick_trait

## can_pickup

## is_cleared

