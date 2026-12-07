# Definitions and editor

Open `/rpgitems editor` to browse definitions. Select an existing definition or choose **Create**. Drafts remain separate until **Save** validates and persists them. **Discard** drops the draft. The inventory is an editor, so use the give command to obtain a real item after saving.

## Editor controls

- Use left and right click to cycle choices or adjust values. Shift changes the step for applicable values.
- Use shift-right-click to remove a modifier, effect, or enchantment entry. Middle-click cycles a native modifier's operation.
- Name, lore, permission, and custom-stat entry can use command text. `/rpgitems set <id> <field> <value...>` updates the current draft.
- Selecting an appearance template adopts its compatible equipment slot and clears conflicting material or model overrides.

## YAML fields

Definitions live under `Items` in `plugins/BeastRPGItems/config.yml`. IDs use lowercase letters, digits, hyphens, and underscores. Start an ID with a letter or digit.

| Key | Purpose |
| --- | --- |
| `Enabled`, `Name`, `Lore`, `Permission` | Availability, display text, and optional per-item access. |
| `Material`, `AppearanceTemplate`, `CustomModelData`, `ItemModel` | Material or appearance. Namespaced item-model support depends on the server API. |
| `EquipmentSlot` | Shared RPG position, such as `AMULET`, `BRACELET`, or `RING`. |
| `NativeSlot` | Native position such as `HAND`, `CHEST`, or `FEET`. |
| `NativeAttributes` | Native modifiers with an attribute key, amount, and operation. |
| `Attributes` | Namespaced custom values available to other plugins. |
| `Effects` | Equipped potion bonuses. Use amplifier `0` for level I. |
| `Enchantments` | Namespaced enchantment keys and levels from the shared service. |

```yaml
Items:
  ember_amulet:
    Enabled: true
    Name: '&cEmber Amulet'
    Lore: ['&7Slot: {slot}', '&7{native-attributes}']
    EquipmentSlot: AMULET
    AppearanceTemplate: ember_amulet
    NativeAttributes:
      - Attribute: 'minecraft:max_health'
        Amount: 2.0
        Operation: ADD_NUMBER
```

Other supported lore tokens include `{id}`, `{name}`, `{attributes}`, `{effects}`, and `{enchants}`. When editing YAML, run `/rpgitems reload`. Invalid settings leave the previous registry active.
