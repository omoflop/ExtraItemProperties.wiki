# extra:instrument

Allows models to be selected based on the item's instrument component

The entries in the `when` field are based off of Minecraft's instrument registry, and currently all entries prefixed with the goat horn's instrument name (ex: `sing`, `seek`, `yearn`, etc...) suffixed with `_goat_horn`. These entries are identifiers so they should be namespaced as well.

```json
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