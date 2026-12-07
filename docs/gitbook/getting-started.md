# Getting started

## Requirements

Install [BeastLib](https://modrinth.com/plugin/beastlib) 1.6.32 or newer and BeastRPGItems into the server's `plugins` directory. The plugin is built against the Spigot 1.20.2 API. Use the Java runtime required by your server. Verify optional integrations against your exact server build.

- Use BeastRPGInventory for its bundled accessory appearance templates and real RPG equipment positions. See [integration details](integrations-and-troubleshooting.md).
- Add BeastEnchants or another compatible shared enchantment provider when an item definition uses configured enchantments.

## Create and test an item

1. Start the server and review `plugins/BeastRPGItems/config.yml`.
2. As an operator, run `/rpgitems list` and grant yourself the bundled `tempered_sword` with `/rpgitems give <player> tempered_sword`.
3. Use `/rpgitems editor` to browse the available definitions or create one with the commands below.
4. Save the draft, issue a fresh item, and equip it in the chosen hand or armor position. RPG accessories use their configured shared slot.

```text
/rpgitems create guardian_blade IRON_SWORD
/rpgitems set guardian_blade name &6Guardian Blade
/rpgitems set guardian_blade native-attribute minecraft:attack_damage 2 ADD_NUMBER
/rpgitems save guardian_blade
/rpgitems give <player> guardian_blade
```

Replace `<player>` with an online player's name. Make room in their inventory before issuing the item. Existing native items keep the modifiers stamped when they were granted.
