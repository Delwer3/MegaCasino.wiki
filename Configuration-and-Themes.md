# Configuration & Visual Themes 🎨

MegaCasino gives server administrators complete control over cabinet block materials, sound effects, particle displays, economy settings, and translations.

---

## ⚙️ `config.yml` (General Settings)

```yaml
# ==============================================================
#           MEGACASINO 3D - GENERAL CONFIGURATION
# ==============================================================

# Official license key (automatically injected on BuiltByBit download or enter manually)
license: "%%__LICENCE_KEY__%%"

# Active language (en, es, zh, fr, ru, de)
language: "en"

# Global default economy mode:
# CHIP   -> Uses physical Casino Chips in inventory (Recommended)
# VAULT  -> Uses Vault economy system (EssentialsX, CMI, etc.)
# CUSTOM -> Uses custom currency item set with /slots setcustomeconomy
# ITEM   -> Uses vanilla inventory items (Emeralds, Diamonds, etc.)
economy:
  mode: "CHIP"
  item: "EMERALD"
  item_name: "&a&lEmerald"

# Official Casino Chip pricing
chips:
  buy_price: 100.0   # Vault money cost to buy 1 chip at ATM
  sell_price: 100.0  # Vault money received when selling 1 chip at ATM

# Global notifications, audio effects, and server broadcasts
notifications:
  chat_broadcast_jackpot: true  # Broadcast message to whole server on legendary Jackpot?
  action_bar: true              # Show dynamic action bar messages during gameplay?
  titles: true                  # Show big titles on screen upon winning?
  sound_effects: true           # Play musical fanfares and coin sounds?
```

---

## 🎨 `themes.yml` (Custom 3D Cabinet Themes)

You can define unlimited visual cabinet themes in `plugins/MegaCasino/themes.yml`:

```yaml
themes:
  # Example: Custom Nether Theme
  nether:
    name: "&c&lNether Fury"
    pedestal_block: "CRIMSON_HYPHAE"
    trim_block: "GOLD_BLOCK"
    console_block: "POLISHED_BLACKSTONE_BRICKS"
    button_block: "REDSTONE_BLOCK"
    cabinet_wall_block: "CRIMSON_PLANKS"
    marquee_block: "QUARTZ_BLOCK"
    screen_back_block: "NETHERITE_BLOCK"
    lever_base_block: "GILDED_BLACKSTONE"
    crown_icon: "&c&l🔥"
    hologram_crown_scale: 0.65
    hologram_marquee_scale: 0.26
    glow_color_rgb: [255, 60, 0]
```

### Customizable Properties:
* `pedestal_block`: Lower support pedestal base.
* `trim_block`: Side accent trim columns.
* `console_block`: Button console shelf.
* `button_block`: The mechanical push button in the center.
* `cabinet_wall_block`: Outer rear and side cabinet walls.
* `screen_back_block`: Background surface behind spinning reels.
* `lever_base_block`: Right-side pivot block holding the mechanical lever.
* `crown_icon`: Floating icon displayed above the cabinet.
* `glow_color_rgb`: `[R, G, B]` glowing outline color.

---

## 🌍 Multi-Language Localization (i18n)

MegaCasino comes bundled with **6 official language files** located in `plugins/MegaCasino/languages/`:

* `messages_en.yml` (English — Default)
* `messages_es.yml` (Spanish)
* `messages_de.yml` (German)
* `messages_fr.yml` (French)
* `messages_ru.yml` (Russian)
* `messages_zh.yml` (Simplified Chinese)

To change languages instantly without restarting:
```bash
/slots lang es
```
Or edit `language: "es"` in `config.yml` and run `/slots reload`.
Every single chat message, title, and action bar message is fully editable!
