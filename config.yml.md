# RareSpawns Configuration

## Overview
config.yml controls how "rare" mobs spawn, their grouping, spawn limits, fireworks, drop sharing and basic protections. Values are YAML keys at the top level. Comments in the config file give additional context — consult the file for examples of group definitions and shared-drops syntax.

```yaml
############################################################
# +------------------------------------------------------+ #
# |                       Config                         | #
# +------------------------------------------------------+ #
############################################################

# Rares have a chance to spawn on any natural mob spawns.
# If spawn-chance is 1000, rares have a 0.1% chance to spawn any time a mob spawns.
spawn-chance: 25000
# I found that 25000 works well for my own server.
# (0.004%)

# Different spawn groups of rares, unaffected by eachother's chances and weights.
# Any rare entity without a group will default to group "default", using settings from the file.
# Any unset settings will use default settings.
spawn-groups:
 group1: # Full example
  id: group1
  chance: 10000
  log-spawns: false # Show spawns in console, this example spawns faster, so we won't show spawns in the console for them.
  spawn-above-ground: true
  spawn-range-max: 50
  spawn-limit:
   amount: 9
   range: 50
  firework: false
  blacklist:
   - WorldName
   - WorldName_nether
   - WorldName_the_end
  shared-drops:
  #- item:amount:chance
  #- material:amount
  #- material:amount:chance
  #- material:min-max:chance
   - template:1
   - DIAMOND:1:20
   - EMERALD:1-4:20
 group2: # All except "id" are optional
  id: group2
  shared-drops: [] # Drops can be empty to not include any shared at all.

# Should rares be forced above ground?
# Otherwise they can spawn in caves.
spawn-above-ground: true

# Maximum distance away from players rares can spawn.
# The upper limit of this setting depends on server settings.
# -1 for unlimited range.
spawn-range-max: 100

# How many rares can spawn in the around each player?
spawn-limit:
 amount: 5 # -1 to disable
 range: 100

# Should we spawn firework where the rare has spawned?
spawn-firework:
 enabled: true
 amount: 5
 delay: 20

# List of worlds where rares won't spawn.
blacklist:
 - WorldName
 - WorldName_nether
 - WorldName_the_end

# Immunity Frames; How often in ticks the rares can be hit, default 20 ticks.
iframes: 20 # This is overridden if the rare has this setting itself.

# How many times RareSpawns should attempt to fix a rare's max health.
# Due to bugs with wolves for example, they quite often get their max health reset to 8, regardless of what is set.
# You can disable this by setting it to -1, but could become an infinite clash if another plugin or datapack is interfering.
health-fix-cap: 7

# Should we remove old removed rares from the world?
remove-old-rares: false

# Items that all rares have a chance to drop
shared-drops:
#- item:amount:chance
#- material:amount
#- material:amount:chance
#- material:min-max:chance
 - template:1
 - DIAMOND:1:20
 - EMERALD:1-4:20
 
```

## Top-level settings

| Setting | Type | Example / Default | Description |
|---|---:|---|---|
| spawn-chance | integer | 25000 | Global baseline spawn chance when a natural mob spawns (larger = rarer). 25000 ≈ 0.004% per natural mob spawn. |
| spawn-groups | map | group1, group2 | Named sets of group-specific overrides. Rares without a group fall back to file defaults. |
| spawn-above-ground | boolean | true | Force rares to spawn above ground. false allows cave spawns. |
| spawn-range-max | integer | 100 | Max distance (blocks) from players where rares can spawn. Use -1 for unlimited. |
| spawn-limit | map | amount: 5, range: 100 | Default per-player spawn cap (see Spawn-limit table). |
| spawn-firework | map | enabled: true, amount: 5, delay: 20 | Firework effect configuration when a rare spawns (see Spawn-firework table). |
| blacklist | list(string) | - WorldName - WorldName_nether | Worlds where rares will not spawn. Use world names. |
| iframes | integer (ticks) | 20 | Immunity frames — how often a rare can be hit (overridable per-rare). |
| health-fix-cap | integer | 7 | How many times the plugin will attempt to fix a rare's max health. -1 disables. |
| remove-old-rares | boolean | false | Whether to remove old/marked rares from the world. |
| shared-drops | list | template:1, DIAMOND:1:20 | Shared drop entries applied to all rares (see Shared-drops syntax table). |

## Spawn-limit (structure)

| Key | Type | Example / Default | Description |
|---|---:|---|---|
| amount | integer | 5 | Number of rares allowed per player-area (-1 to disable). |
| range | integer | 100 | Radius in blocks used to count rares for the limit. |

## Spawn-firework (structure)

| Key | Type | Example / Default | Description |
|---|---:|---|---|
| enabled | boolean | true | Whether to spawn fireworks on rare spawn. |
| amount | integer | 5 | Number of fireworks to spawn. |
| delay | integer (ticks) | 20 | Ticks to wait between fireworks. |

## Group-specific settings (each entry in spawn-groups)

| Key | Type | Example / Default | Description |
|---|---:|---|---|
| id | string | group1 | Identifier for the group (recommended to match the map key). |
| chance | integer | 10000 | Group-specific chance modifier for rares in this group. |
| log-spawns | boolean | false | Log spawn events for this group to console (useful for debugging). |
| spawn-above-ground | boolean | true | Override global spawn-above-ground for this group. |
| spawn-range-max | integer | 50 | Override global spawn-range-max for this group. |
| spawn-limit | map | amount: 9, range: 50 | Group-specific spawn-limit (same structure as global). |
| firework | boolean | false | Whether this group triggers fireworks on spawn. |
| blacklist | list(string) | - WorldName | Worlds excluded for this group specifically. |
| shared-drops | list | - template:1 or [] | Group-local shared drops. `[]` disables group shared-drops. |

## Shared-drops syntax (supported formats)

| Format | Meaning | Examples |
|---|---|---|
| material:amount | Drop fixed amount | DIAMOND:1 |
| material:amount:chance | Drop with chance value | DIAMOND:1:20 |
| material:min-max:chance | Drop random amount in range with chance | EMERALD:1-4:20 |
| template:amount | Reference to a template drop | template:1 |

Notes: chances are integer values used by the plugin's drop logic (see config examples for typical usage).

## Examples & common tweaks

| Goal | Quick change |
|---|---|
| Make rares more common | Decrease spawn-chance (e.g., from 25000 → 10000). |
| Allow cave rares | Set spawn-above-ground: false. |
| Reduce rares on busy servers | Lower spawn-limit.amount and/or spawn-range-max. |
| Turn off fireworks globally | spawn-firework.enabled: false |

## Troubleshooting hints

| Symptom | Likely cause / check |
|---|---|
| Rares have wrong max health | Increase health-fix-cap or inspect conflicting plugins/datapacks. |
| Rares not spawning | Confirm worlds aren't blacklisted; check spawn-chance and spawn-range-max. |
| Inconsistent spawn behavior | Enable group log-spawns for debugging. |
