TODO: explain how it works, the hierarchy (children/parent), what is manipulated by the lua (hash/id/etc.)

# ecs:root

`ecs:root( self )` is the parent of the parent of the parent (etc.) of `self`?

# ecs:parent

`ecs:parent( self )` get the parent of `self`

`self:parent()` is identical to `ecs:parent( self )`?

# ecs:children

`ecs:children( entity )` is the list of all the children of `entity`

# child

`item:child("blueprint_name")` gets the child of `item` that matches the blueprint name

# attach

`item:attach("blueprint_name")` creates a new entity with this blueprint and attaches it to `item`

# ecs:add

`ecs:add(entity,"blueprint_name")`: what difference with attach?