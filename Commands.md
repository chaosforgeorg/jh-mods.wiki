# Commands

The list of commands. Useful for `on_pre_command` and `on_post_command` callbacks.

## COMMAND_ACTIVATE

The being activates a terminal / hacks something (?)

## COMMAND_DROP

The being drops something

## COMMAND_MOVE_E

The being moves EAST

## COMMAND_MOVE_N

The being moves NORTH

## COMMAND_MOVE_S

The being moves SOUTH

## COMMAND_MOVE_W

The being moves WEST

## COMMAND_PICKUP

The being pick something up

## COMMAND_REARM

The being changes weapon

## COMMAND_RELOAD

The being reloads

## COMMAND_USE

The being uses a consumable

## COMMAND_WAIT

The being waits

# Not actually commands

COMMAND_MOVE and COMMAND_MOVE_F are commands that are never (?) issued by the game. They are here to check whether an entity moved or not (not matter the direction) with the following test: `if last >= COMMAND_MOVE and last <= COMMAND_MOVE_F then`.
