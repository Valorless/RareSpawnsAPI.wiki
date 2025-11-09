# Commands & Permissions
`<>` is required - `[]` is optional<br>
Command alias: `/rarespawns` `/rares` `/rare`

| Command | Example | Permission | Description |
| :---------------- | :------ | :------ | :---- |
| `/rare item <id> [random]` | `/rare item template true` | `rarespawns.item` | Give yourself a custom item from RareSpawns, with or without randomized stats. _(if applicable)_ |
| `/rare spawn <id> [player]` | `/rare spawn template Alynie` | `rarespawns.spawn` | Spawn an entity from RareSpawns where you're looking, or on another player. |
| `/rare kill <range>` | `/rare kill 5` | `rarespawns.kill` | Kill ALL rares in a range around you. |
| `/rare reload [section]` | `/rare reload entities` | `rarespawns.reload` | Reload all or select parts of the plugin. |

## 👑 Premium
| Command | Example | Permission | Description |
| :---------------- | :------ | :------ | :---- |
| `/rare optout` | `/rare optout` | `rarespawns.optout` | Opt out of rare spawning around you. _(Or in, if you're already out)_ |

## Raw permissions from plugin.yml
```yaml
permissions:
  rarespawns.*:
    description: Gives access to all RareSpawns commands.
    children:
      rarespawns.reload: true
      rarespawns.item: true
      rarespawns.spawn: true
      rarespawns.kill: true
      rarespawns.optout: true
  rarespawns.reload:
    description: Allows you to reload the configuration.
    default: op
  rarespawns.item:
    description: Allows you to spawn in items from the plugin.
    default: op
  rarespawns.spawn:
    description: Allows you to spawn in entities from the plugin.
    default: op
  rarespawns.kill:
    description: Allows you to kill rare entities from the plugin, using the command.
    default: op
  rarespawns.optout:
    description: Allows you to opt-out of rares spawning near you.
    default: op
  
```