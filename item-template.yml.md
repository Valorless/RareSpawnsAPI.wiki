# Item Template

## Overview
- Purpose: Define custom items used by RareSpawns (equipment, power-items, drops, soul items, etc.).
- Required: Only `material` is strictly required by the template; other keys are optional.<br>(Please note that certain sections require some of their keys to work)

Click here to view the full [template.yml](https://github.com/Valorless/RareSpawnsLite/blob/main/items/template.yml) file.

---

## update-item
- Type: boolean
- Description: If true, the plugin will attempt to replace the in-game item with a rebuilt version when it finds it.
- Default/example:
```yaml
update-item: false
```

---

## Identity: item-name, display-name, lore
- item-name: internal identifier (informational)
- display-name: visible name shown to players (supports color codes like `&6`)
- lore: list of lore lines (supports color codes)
Example:
```yaml
item-name: 'Dragon Slayer'
display-name: '&6Dragon Slayer'
lore:
 - '&bForged in dragonfire'
 - 'Wielder gains the strength of ancients'
```

---

## Material, amount & stacking
- material: REQUIRED — Minecraft material enum (e.g., `IRON_SWORD`, `DIAMOND`, `PAPER`)
- amount: integer — how many in a stack
- max-stack: integer — max stack size (1–99 in template)
Example:
```yaml
material: IRON_SWORD
amount: 1
max-stack: 1
```

---

## Model & visuals
- model-data: numeric custom model data (resource pack)
- item-model: string (custom model key)
- head-texture: base64 skin data for player-head items
Example:
```yaml
model-data: 12345
item-model: 'minecraft:cool-model'
head-texture: 'eyJ0ZXh0dXJlcyI6...'
```

---

## Durability
- durability: numeric durability value (custom for the item)
- missing-durability: value used/shown when item is missing durability
- unbreakable: boolean — prevent vanilla breaking
Example:
```yaml
durability: 1000
missing-durability: 200
unbreakable: false
```

---

## Rarity & tooltip settings
- rarity: item rarity enum (e.g., `EPIC`)
- hide-tooltip: boolean — hide tooltip (if supported)
- tooltip-style: namespaced key for custom tooltip display
Example:
```yaml
rarity: EPIC
hide-tooltip: false
tooltip-style: namespace:key
```

---

## Enchantments
- Syntax entries: `ENCHANTMENT:level` or `ENCHANTMENT:min-max`
- Example:
```yaml
enchants:
 - SHARPNESS:5-7
 - UNBREAKING:1-3
 - MENDING:0-1
```
- For enchanted books, see `stored-enchantments` section.

---

## Attributes
- Syntax:
  - `ATTRIBUTE:min_max:slot:operation` or
  - `ATTRIBUTE:value:slot:operation`
- Examples:
```yaml
attributes:
 - ATTACK_DAMAGE:12_15:MAINHAND:ADD_NUMBER
 - ATTACK_SPEED:0.15:MAINHAND:ADD_SCALAR
```
- Notes: Use `_` for negative ranges because `-` is the YAML minus indicator.

---

## Item flags
- `item-flags` is a list of Bukkit ItemFlag values (e.g., `HIDE_ENCHANTS`)
Example:
```yaml
item-flags:
 - HIDE_ENCHANTS
```

---

## NBT & Tags
- nbt: list of NBT key:value:type (type = STRING, INTEGER, BOOLEAN, DOUBLE)
- tags: namespaced tags in format `namespace:key:value:type`
Example:
```yaml
nbt:
 - key:value:STRING
tags:
 - mynamespace:power:1:INTEGER
```

---

## Misc (use-cooldown, use-remainder, trim, dyed, soulbound)
- use-cooldown: group/time configuration for item use cooldowns (1.21.2+)
```yaml
use-cooldown:
 cooldown: 1.5
 group: rarespawns:cooldown
```
- use-remainder: item given back (e.g., `STONE_SWORD:1`)
- trim: model trim pattern/material
- dyed: hex color for leather armor
- soulbound: boolean — keep through death
Examples:
```yaml
use-remainder: STONE_SWORD:1
trim:
 pattern: minecraft:snout
 material: minecraft:copper
dyed: '#63faff'
soulbound: false
```

---

## Banner patterns
- List of `PATTERN:DYE` entries:
```yaml
banner-patterns:
 - RHOMBUS:CYAN
 - STRIPE_BOTTOM:LIGHT_GRAY
```

---

## Potion effects
- For potions or tipped arrows: `EFFECT:level:duration:ambient:particles:icon`
- Duration is in ticks (20 ticks = 1 second)
Example:
```yaml
potion-effects:
 - SPEED:1:20
 - STRENGTH:2:200:false:true:false
```

---

## Stored enchantments (enchanted book)
- `enchant:level` entries under `stored-enchantments`:
```yaml
stored-enchantments:
 - UNBREAKING:5
 - LOOTING:4
 - MENDING
```

---

## Totem
- totem.rez: whether it resurrects
- totem.held: must be held to work
- totem.sound: sound to play on use
Example:
```yaml
totem:
 resurrect: true
 held: false
 sound: ITEM_GOAT_HORN_SOUND_4:1.0:1.0
```

---

## Spawner
- Defines an item that acts as a spawner when used.
- Keys: `type`, `spawn-count`, `delay`, `min-spawn-delay`, `max-spawn-delay`, `max-nearby-entities`
Example:
```yaml
spawner:
 type: ZOMBIE
 spawn-count: 5
 delay: 200
 min-spawn-delay: 100
 max-spawn-delay: 600
 max-nearby-entities: 7
```

---

## Sounds
- `sounds` subkeys: pickup, drop, break (sound:volume:pitch)
Example:
```yaml
sounds:
 pickup: BLOCK_RESPAWN_ANCHOR_CHARGE:1.3:1.0
 drop: BLOCK_RESPAWN_ANCHOR_DEPLETE:1.0:0.7
 break: ENTITY_ITEM_BREAK
```

---

## Drops multiplier
- Controls harvested amounts/behaviour for crops, shearing, etc.
Example:
```yaml
drops-multiplier:
 crops: 1.0
 harvesting: 1.0
 shearing: 1.4
```

---

## Food
- Food attributes: `hunger`, `saturation`, `eat-speed`, `converts-to`, `can-always-eat`, `effects`, `sound`, `particles`, `animation`
- Example (honey bottle style):
### Pre-1.21.4
```yaml
food:
 hunger: 6
 saturation: 1.2
 eat-speed: 1.61
 converts-to: GLASS_BOTTLE
 can-always-eat: false
 effects:
  - SPEED:1:200:0.5
 sound-done: ENTITY_ENDERMAN_SCREAM:1.2:0.6
```
### 1.21.4+
```yaml
food:
 hunger: 6
 saturation: 1.2
 eat-speed: 1.61
 can-always-eat: false
 effects:
  - SPEED:1:200:0.5
 sound: ENTITY_GENERIC_EAT
 sound-done: ENTITY_ENDERMAN_SCREAM:1.2:0.6
 particles: true
 animation: EAT
```
---

## Tool
- Define custom tool behaviour (mining-speed, damage-per-block, allowed blocks)
Example:
```yaml
tool:
 base: IRON_PICKAXE
 mining-speed: 6.0
 damage-per-block: 1
 blocks:
  - STONE
  - IRON_ORE
```

---

## Playable (jukebox songs)
- song: namespaced song key (e.g., `minecraft:pigstep`)
- song-tooltip: boolean to show in tooltip
Example:
```yaml
playable:
 song: minecraft:pigstep
 song-tooltip: true
```

---

## Knowledge book & Written book
- knowledge-book: recipe key to reveal
- written-book: title, author, generation, pages (pages can be keyed any way)
Example:
```yaml
knowledge-book: minecraft:beacon
written-book:
 title: 'Cool Book'
 author: 'Mc. Cool Guy'
 generation: TATTERED
 pages:
  '0':
   - 'First page line 1'
   - 'First page line 2'
```

---

## Equippable (1.21.2+)
- Configure equippable behavior for wearable items (slot, model, glider, overlay, etc.)
Example:
```yaml
equippable:
 slot: CHEST
 model: namespace:key
 glider: true
 damage-on-hurt: true
 equip-sound: ITEM_ARMOR_EQUIP_GENERIC
 allowed-entities:
  - PLAYER
```

---

## Egg (Regular eggs)
- egg.hatch: boolean
- egg.type: entity type to hatch
- egg.amount: number of mobs spawned
- egg.sound: sound when thrown
Example:
```yaml
egg:
 hatch: true
 type: ZOMBIE
 amount: 1
 sound: ENTITY_ENDERMAN_SCREAM:1.0:0.8
```

---

## Soulstone
- Right-click item to summon entity defined by `entity`
Example:
```yaml
soulstone:
 entity: template
 sound: ENTITY_EVOKER_CAST_SPELL:1.0:1.0
```

---

## PowerItem (custom mechanics feature) - Premium [[Power Item Component|poweritemcomponent]]
- Power items have types: `BREAKER`, `REDSTONE`, `TROWEL`
- Common keys: `type`, `consumable`, `blocks`, `worlds`, `drops`, `trowel-delay`, `trowel-cost`, `permission`, `sound`
- Example:
```yaml
poweritem:
 type: 'TROWEL'
 consumable: true
 trowel-delay: 100
 trowel-cost: 1
 permission: template.use
 sound: BLOCK_END_PORTAL_FRAME_FILL:1.0:1.0
```
- Note: If TROWEL and a PAPER in hotbar carries a Nexo note-block id, RareSpawns can place that block automatically when Nexo is enabled.

---

## Soul-harvester (custom progression mechanic) - Premium [[Soul Harvester Component|soulharvestercomponent]]
- Complex section for items that gain "souls" and unlock upgrades.
- Keys include `gain-method`, `souls-per-gain`, `max-souls`, `upgrades` map with nested configuration for many upgrade types (attribute/enchantment/power/modeldata/itemmodel, etc.)
- Example snippet:
```yaml
soul-harvester:
 gain-method: KILL
 souls-per-gain: 1
 max-souls: 1000
 upgrades:
  upgrade1:
   uniqueid: 9307b8ed
   type: ATTRIBUTE
   souls-required: 100
   attribute:
    attribute: GENERIC_ATTACK_DAMAGE
    amount: 0.2
    operation: ADD_SCALAR
    slot: MAINHAND
```
- WARNING: Editing `uniqueid` on an existing item may break progression on already-issued items.

---

## Other keys and notes
- Many keys reference Bukkit enums and APIs — links in the template point to helpchat docs for supported values.
- Ranges: min-max patterns are supported for several keys (e.g., enchant levels and attribute ranges).
- Chance syntax: Some drop entries support `:chance` or `min-max:chance`. For example `DIAMOND:1:20` (1 diamond with 20 chance weight).

---

## Minimal example
```yaml
item-name: 'Simple Gem'
display-name: '&bSimple Gem'
material: DIAMOND
amount: 1
rarity: COMMON
```

---

## Full example (combines many sections)
```yaml
item-name: 'Dragon Slayer'
display-name: '&6Dragon Slayer'
lore:
 - '&bline1'
 - 'line2'
material: IRON_SWORD
amount: 1
max-stack: 1
model-data: 0
durability: 1000
unbreakable: false
rarity: EPIC
enchants:
 - SHARPNESS:5-7
attributes:
 - ATTACK_DAMAGE:12_15:MAINHAND:ADD_NUMBER
item-flags:
 - HIDE_ENCHANTS
nbt:
 - key:value:STRING
use-cooldown:
 cooldown: 1.5
 group: rarespawns:cooldown
totem:
 resurrect: true
 sound: ITEM_GOAT_HORN_SOUND_4:1.0:1.0
poweritem:
 type: 'TROWEL'
 consumable: true
 trowel-delay: 100
permission: template.use
```

---

## Testing & troubleshooting
- After editing an item file:
  1. Save and restart/reload the server or plugin (use plugin reload command if available).
  2. Use RareSpawns commands or spawn a rare to obtain the item for testing (or give via in-game or server command).
  3. If the item looks wrong, check console for parsing/validation messages.
  4. For NBT/tags or integration-specific features (Nexo/ItemsAdder/Oraxen), ensure those plugins are installed and active if you reference their items.

---

## Best practices
- Keep items small and well-documented in comments.
- Use `update-item: true` only for carefully-managed items you control (it will change player items).
- Back up existing item files before making structural changes (especially before editing `uniqueid` values).
- Test complex mechanics (soul-harvester, poweritem) on a staging server.
