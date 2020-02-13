It is a fork to request a [pull](https://github.com/rlf/uSkyBlock/pull/1249) to made
a more flexible method to populate newly created islands in [uSkyBlock](https://github.com/rlf/uSkyBlock).

## The aims of this fork
* to set the SkyBlock origin to (orgx,orgz)
* to set the quadrants where new islands are about to be deployed

Therefore I have introduced new settings in config.yml
under the island: section as follows:

`    # [integer] The x origin for the first placement.`
    `orgx: 0`

    `# [integer] The z origin for the first placement.`
    `orgz: 0`

    `# [string] Path for the placement as:`
    `# N:   Northern hemisphere only`
    `# NE:  North-Eastern quadrant only`
    `# !NE: North-Eastern quadrant is forbidden`
    `# E:   Eastern`
    `# SE:  South-Eastern`
    `# !SE: Forbid South-East`
    `# S:   Southern hemisphere`
    `# SW:  South-West`
    `# !SW: Forbid South-West`
    `# W:   Western`
    `# NW:  North-West`
    `# !NW: Forbid North-West`
    `# UNI: No restrictions (default)`
    `path: UNI`

The support code to implement these features are included.
(in Settings and IslandLocatorLogic)

## Background

I'd like to create a SkyWorld with prefilled regions and a living SkyBlock.
Those are:
Northern hemisphere - SkyGrid with tons of secrets
Spawn region with a Sky City (nowadays CityWorld)
South-Eastern region with ancient dead SkyBlocks and SkyLands
South-West: the new living SkyBlock

## Notes

If I am using VoidGenerator-1.4.2 by default in bukkit.yml as

`worlds:`
  `Void:`
    `generator: VoidGenerator:THE_VOID`

uSkyblock brings me the new location, but no island is generated....
I've fixed it by deleting this generator section, and use vanilla ones in server.properties as:

`level-type=buffet`
`generator-settings={"biome_source"\:{"type"\:"minecraft\:vanilla_layered","options"\:{"biomes"\:[]}},"chunk_generator"\:{"type"\:"minecraft\:floating_islands","options"\:{"default_block"\:"minecraft\:stone","default_fluid"\:"minecraft\:water"}}}`

for Multi-Biome SkyLands, or

`level-type=buffet`
`generator-settings={"biome_source"\:{"type"\:"minecraft\:fixed","options"\:{"biomes"\:["minecraft\:jungle"]}},"chunk_generator"\:{"type"\:"minecraft\:floating_islands","options"\:{"default_block"\:"minecraft\:stone","default_fluid"\:"minecraft\:water"}}}`

for Jungle only...

That's all for now Folks...
