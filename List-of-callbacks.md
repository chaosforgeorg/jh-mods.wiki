Callbacks are Lua functions that are automatically called by the engine when some conditions are met.

[CPIOD: this is very much a work in progress… It would be great to sort them by the type of blueprint they can be applied to]

## on_action

Called when the entity can act (?)

Applies to: entities

    function ( self, entity, time_passed, last )

time_passed: in-game time since the last call

entity: the entity this object is attached to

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

## on_area_damage

## on_attach

## on_attacked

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

## on_create

Applies to: everything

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

## on_noise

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

## on_timer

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

