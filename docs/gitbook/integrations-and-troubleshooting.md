# Integrations and troubleshooting

## Equipment and stats

Native modifiers are saved on real items and keep the base material's normal attributes. RPG accessory bonuses use genuinely equipped shared-service positions. Carrying an accessory or viewing its preview leaves those bonuses inactive. With an enabled provider, an equipped item can supply potion effects and custom stat data. A custom number such as `beastrpgitems:critical_chance` requires a consumer integration to affect combat.

The bundled Aether Ring, Ember Amulet, and Brass Warden Bracelet appearances use BeastRPGInventory's shared templates. RPG container positions such as quiver or backpack require a compatible genuine container template.

## Common checks

| Symptom | Check |
| --- | --- |
| Item grant is refused | Check the definition ID, recipient permission, available space, and whether the recipient is online. |
| Template or enchantment is unavailable | Check that the corresponding shared service loaded and that the ID or key is registered. |
| Accessory bonuses do not appear | Check the definition's permission, item identity, real equipped position, and active RPG inventory provider. |
| A potion bonus is visible briefly after unequipping | Equipment effects refresh for short intervals and expire when refreshes stop. |
| An old sword retains its former stats | Grant a fresh sword to test current native modifiers. |
| Reload fails | Correct the logged field or value and retry. The previously valid definitions stay active. |

For help, include your BeastRPGItems and BeastLib versions, the Minecraft server build, the item ID, and the relevant console message. [Beast Community Discord](https://discord.com/invite/a2pdAsPS7G)
