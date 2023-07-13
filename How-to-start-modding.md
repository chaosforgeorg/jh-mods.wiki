0. Extract the Lua files with nvc extraction
1. Most files of interest related to be behavior of the game is in `data/lua/jh/data`
2. To create a mod, create a new directory in `[JH main directory]/mods/` and a file `main.lua` in it

# How to create a challenge

Most challenges follow the same pattern: it register a new blueprint with the special rules and a new blueprint that defines the challenges itself. For example:

```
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

```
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