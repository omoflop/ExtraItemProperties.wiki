# minecraft:component
(Only in 1.21.4, and mod version 1.1.0+)
Backports the minecraft:component property from the 1.21.5 snapshots. 

More info here
[https://minecraft.wiki/w/Items_model_definition#component_2](https://minecraft.wiki/w/Items_model_definition#component_2)

# extra:instrument

Allows models to be selected based on the item's instrument component

The entries in the `when` field are based off of Minecraft's instrument registry, and currently all entries prefixed with the goat horn's instrument name (ex: `sing`, `seek`, `yearn`, etc...) suffixed with `_goat_horn`. These entries are identifiers so they should be namespaced as well.


```json
// Path is "assets/minecraft/items/goat_horn.json"
{
  "model": {
    "type": "minecraft:select",
    "property": "extra:instrument",
    "cases": [
      {
        "model": {
          "type": "minecraft:model",
          "model": "minecraft:item/sing_goat_horn"
        },
        "when": [
          "minecraft:sing_goat_horn"
        ]
      }
    ],
    "fallback": {
      "type": "minecraft:model",
      "model": "minecraft:item/goat_horn"
    }
  }
}
```
This example changes the model of the goat horn if it's the "Sing" instrument.

***

# extra:biome

Allows models to be selected based on the biome the item is in. This functionality has also been expanded to work with item entities, item frame entities, or any other entity that renders an item.

The entries in the `when` field are based off of Minecraft's biome registry, so modded or datapack biomes will work as well. Biome tags are currently not supported.

```json
// Path is "assets/minecraft/items/bone.json"
{
  "model": {
    "type": "minecraft:select",
    "property": "extra:biome",
    "cases": [
      {
        "model": {
          "type": "minecraft:model",
          "model": "minecraft:item/wither_bone"
        },
        "when": [
          "minecraft:soul_sand_valley"
        ]
      }
    ],
    "fallback": {
      "type": "minecraft:model",
      "model": "minecraft:item/bone"
    }
  }
}
```
This example changes the model of the bone to appear like a wither skeleton bone while in the soul sand valley biome.