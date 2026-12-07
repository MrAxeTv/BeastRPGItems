# Commands and permissions

Use `/rpgitems`, `/britems`, or `/rpgitem`. The bundled permissions below default to operators. `beastrpgitems.admin` grants the other administrative permissions.

| Subcommand | Permission | Action |
| --- | --- | --- |
| `list` | `beastrpgitems.admin` | List registered definitions. |
| `give <player> <id> [amount]` | `beastrpgitems.give` | Give a registered item to an online player. |
| `reload` | `beastrpgitems.reload` | Validate and reload definitions from disk. |
| `editor [id]` | `beastrpgitems.editor` | Browse definitions or open a draft. |
| `create <id> [material]` | `beastrpgitems.editor` | Start a new draft. |
| `set <id> <field> <value...>` | `beastrpgitems.editor` | Edit a named draft. |
| `save [id]` | `beastrpgitems.editor` | Commit a valid draft. |
| `discard [id]` | `beastrpgitems.editor` | Drop unsaved edits. |

Examples of text fields are `name`, `lore add <text>`, `permission <node>`, `native-attribute <key> <amount> [operation]`, and `effect <key> <amplifier>`. The editor shows command syntax for fields that accept text. A definition's optional `Permission` applies to the recipient at grant time and to plugin-managed equipped bonuses. Native modifiers already stamped on items continue to follow Minecraft's equipment rules.
