# Dyed End (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Dyed End in the game](./docs/cover.webp)

![craft](./docs/craft.webp)
<!-- /pictures -->

Unofficial Marrow port of [Dyed End](https://github.com/StarWithRockDots/dyedend) by StarWithRockDots (MIT), for Minecraft `26.4.1` and Marrow `0.3.16`.

Not made by, endorsed by, or affiliated with StarWithRockDots or Mojang Studios.

## What this mod does

End stone bricks in all sixteen dye colours, with stairs, slabs and walls. Craft eight end stone bricks around a dye; the stonecutter makes the shapes.

The textures differ from the original: upstream recolours Minecraft's art, so this port draws its own brick pattern in the same colours.

## Install

In the Marrow launcher, or `marrow add dyedend`.

## Status

Tested with `check --strict-wiring`, content tests, `pack` and a full compile. Its in-game test, [`tests/e2e/dyedend.json`](./tests/e2e/dyedend.json), passes in the real Minecraft 26.4.1.

## Better than the original

- **Stairs and slabs count as stairs and slabs.** Upstream's only block tags are walls and pickaxe (`data/minecraft/tags/blocks`), so its stairs and slabs are missing from `#minecraft:stairs` and `#minecraft:slabs`. Here all 32 are in them.

## License

Port code is MIT (`LICENSE`). The upstream license is in `LICENSE-UPSTREAM`. See `THIRD_PARTY_NOTICES.md`.
