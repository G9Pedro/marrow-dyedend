# Parity with upstream

Upstream: https://github.com/StarWithRockDots/dyedend, commit `09d77e6d369e31e5910a7eb0204c92c645faded6` (Minecraft 1.20.1).

| Upstream | Here |
|---|---|
| 64 blocks in the `dyedend` namespace | same ids |
| Strength 3, blast resistance 9, pickaxe, note block bass drum, map colours | same |
| Recipes take `c:<colour>_dyes` | `c:dyes/<colour>`, the tag of this Minecraft version |
| A double slab drops two | same |
| Coloured blocks tab, with the vanilla end stone brick blocks moved in between | the 64 blocks after pink concrete powder; vanilla blocks stay where they are |
| Walls in `minecraft:walls` | same; stairs and slabs are also in the vanilla stair and slab tags |
| Textures are recoloured Minecraft end stone bricks | our own brick pattern in the same colours, because Minecraft art is not shipped |
