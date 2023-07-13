# Level

(cpiod: to document…)

## level:activate

## level:add_entity

Add an entity to some location.

    self:add_entity( "cryoberos", portal_area:random_coord() )

## level:apply_damage

Apply damage. Parameters: origin, target, amount, ?, damage type

    world:get_level():apply_damage( self, who, 5, ivec2(), "internal" )

## level:around

Used for level generation

## level:beings

Get a list of beings

    for e in l:beings() do

## level:beings_in_area

Get a list of beings in an area

## level:beings_in_cone

Not used in the code

## level:can_close

## level:can_fire

## level:can_melee

## level:can_move

## level:can_reload

## level:can_see_entity

## level:cdistance

## level:change_state

## level:coords

## level:coord_see_entity

## level:distance

## level:drop_all

## level:drop_coord

## level:drop_entity

## level:drop_item

## level:enemies

## level:entities

Get the list of entities

    for e in l:entities() do

## level:entity_find

Find some entity at a location (difference with get_entity?). Don’t use.

    world:destroy( level:entity_find( c, "freeze_smoke_cloud" ) )

## level:find_coord

## level:fire

## level:get_area

## level:get_being

## level:get_being_raw

## level:get_cell_flags

## level:get_entity

Get an entity at a location.

    local d = l:get_entity( c, "cryomancer_crack" )

## level:get_item

## level:get_max_cover

## level:get_nid

## level:get_npc

## level:get_rotation_between

## level:get_summon_coord

## level:hard_place_entity

## level:is_alive

## level:is_shootable

## level:is_visible

## level:melee

## level:next_move_towards

## level:pathfinder_test

## level:pickup

## level:pickup_drop

## level:place_entity

## level:random_coord

## level:raw_get_cell

## level:recursive_entity_find

## level:reload

## level:remove_entity

## level:reveal

## level:rotate_towards

## level:rscan

## level:set_cell

## level:set_cell_flag

## level:set_explored

## level:swap_weapon

## level:targets

## level:try_move

## level:use

