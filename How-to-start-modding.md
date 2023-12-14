0. Extract the Lua files by running `jh --extract core.nvc` in a terminal in the JH install folder.
1. Most files related to be behavior of the game is in `data/lua/jh/data`
2. To create a mod, create a new directory in `[JH main directory]/mods/` and a file `main.lua` in it
3. To import lua files, use `nova.require "access_path"`
4. To print in the log file, use `nova.log` or `nova.warning`

# How to create a challenge

Most challenges follow the same pattern: it register a new blueprint with the special rules and a new blueprint that defines the challenges itself. For example:

```lua
register_blueprint "runtime_impatience"
{
    flags = { EF_NOPICKUP }, 
    callbacks = {
        can_pickup = [[
            function( self, player, item )
                if item.flags.data[ EF_CONSUMABLE ] and not item.weapon then
                    local use = world:get_level():use( player, item, player:get_position() )
                    if use > 0 then 
                        return use
                    end
                    return -1
                end
                return 0
            end
        ]],
    },
}

register_blueprint "challenge_impatience"
{
    text = {
        name   = "Angel of Impatience",
        desc   = "You need to kill NOW! No time to carry all those medkits and stimpacks, you use them immediately on pickup!\n\nRating   : {RHARD}",
        rating = "HARD",
        abbr   = "AoI",
        letter = "I",
    },
    challenge = {
        type      = "challenge",
        rank      = 4,
        group     = "impatience",
    },
    callbacks = {
        on_create_player = [[
            function( self, player )
                player:attach( "runtime_impatience" )
            end
        ]],
    },
}
```

The runtime is just a way to introduce new callbacks to player action. You can check the list of available callbacks [here](https://github.com/chaosforgeorg/jh-mods/wiki/List-of-callbacks).

The second blueprint defines the challenge and includes the description, etc. The `on_create_player` allows to modify the creation of the player (for example, by removing a weapon or adding one, etc.). Remember to attach the runtime you defined!

# How to create a trait

Take a look at this old trait:

```lua
register_blueprint "trait_golddigger"
{
	blueprint = "trait",
	text = {
		name   = "Golddigger",
		desc   = "Reveal loot boxes on the minimap",
		full   = "You know where the booty is! You always sense where the good stuff is hidden -- thanks to that all boxes are revealed on the minimap.",
		abbr   = "Gld",
	},
	callbacks = {
		on_activate = [=[
			function(self,entity)
				entity:attach( "trait_golddigger" )
				leveltk.reveal_lootboxes( world:get_level() )
			end
		]=],
		on_enter_level = [=[
			function ( self, entity, reenter )
				if reenter then return end
				leveltk.reveal_lootboxes( world:get_level() )
			end
		]=],
	},
}
```

The list of callbacks define the action of the trait. Here, `on_activate` is called when the trait is purchased.

(cpiod: the trait API is changing, I’ll complete later this part)

# How to create a new class

# How to create a new item (weapon, enemy, perk, etc.)

They all follow the same pattern. Each item is described by a blueprint. Take a look at a blueprint of the same category to see how they are structured.

You can defined a base blueprint so every value you do not define in your blueprint will have by default the value of the base blueprint:
`blueprint = "auto_rifle"`

Weight is proportional to the probability of appearance: smaller weight, smaller probability. dmin (resp. dmax, dmed) is the minimum (resp. maximum, mean) appearance depth.

# Change existing code

If you want to modify existing stuff (nerf an enemy, buff a weapon, or the contrary), you can just put the modified blueprint in your code with the same name as the original. Your modified version will override the original definition.