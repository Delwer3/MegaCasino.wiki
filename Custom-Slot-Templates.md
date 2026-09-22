# Modular Custom Slot Machine Templates (`/types/`) 🛠️

MegaCasino features a 100% modular, file-driven slot template architecture. Instead of hardcoded symbols and payouts, every slot machine type is defined in its own YAML file inside:

```text
plugins/MegaCasino/types/<template_name>.yml
```

You can create unlimited custom slot machines with unique themes, currencies, symbols, custom items, custom model data, and console command rewards!

---

## 📂 Pre-Installed Templates

MegaCasino comes bundled with **11 ready-to-play templates**:

| Template ID | Display Name | Currency | Theme | Highlights |
| :--- | :--- | :--- | :--- | :--- |
| `classic.yml` | ★ Classic Slot Machine ★ | `CHIP` | `classic` | Traditional Vegas casino with TNT trap and Totem jackpot. |
| `vip.yml` | 👑 VIP High-Roller Slots 👑 | `vip_chip` | `vip` | High stakes, no TNT trap, 150x Legendary Totem jackpot. |
| `vault_slots.yml` | Casino Royale ($500) | `VAULT` | `emerald` | Direct Vault economy spin ($500) with $50,000 Heavy Core grand prize. |
| `cyber_slots.yml` | Cyberpunk 2077 | `cyber_chip`| `cyberpunk` | Electric particles, bit sounds, and Cyber Core matrix reward. |
| `nether_inferno.yml`| Nether Inferno | `NETHERITE_INGOT`| `nether` | Direct physical Netherite ingot bets, wither sounds, Supreme Star prize. |
| `diamond_rush.yml` | Diamond Rush | `DIAMOND` | `classic` | 1 Diamond per spin, pling sounds, Star of the Deep reward. |
| `lucky_token_slots.yml`| Lucky Token Casino | `lucky_token`| `vip` | Custom community tokens, chime effects, Cosmos Beacon reward. |
| `pirate_treasure.yml` | Pirate Treasure | `GOLD_NUGGET` | `pirate` | 1 Gold Nugget per spin with Heart of the Sea jackpot. |
| `pobres.yml` | Beggar Slots ($100) | `VAULT` | `pobre` | Rustic wooden cabinet with gravel sounds and Iron Golem jackpot. |
| `royal_vip.yml` | Royal VIP High-Roller | `vip_chip` | `vip` | Elite VIP token machine with grand announcements. |
| `netherite.yml` | Underworld Casino | `NETHERITE_INGOT`| `nether` | Nether themed high-risk slot machine. |

---

## 📝 Creating a New Template (Step-by-Step)

To create a new slot machine type, simply create a new file in `plugins/MegaCasino/types/custom_slots.yml`:

```yaml
id: custom_slots
display_name: '&6&l★ DRAGON SLOTS ★'

# Economy Configuration
economy:
  type: CHIP          # CHIP, vip_chip, VAULT, or material like DIAMOND
  default_cost: 2.0   # 2 chips per spin

# Visual Cabinet Styling
visuals:
  theme: nether       # Any theme defined in themes.yml
  show_glow: true
  particles:
    idle: FLAME
    spinning: CRIT
    jackpot: TOTEM_OF_UNDYING
  sounds:
    lever: BLOCK_LEVER_CLICK
    spinning: BLOCK_NOTE_BLOCK_BIT
    reel_stop: BLOCK_NOTE_BLOCK_BELL
    win: ENTITY_EXPERIENCE_ORB_PICKUP
    jackpot: UI_TOAST_CHALLENGE_COMPLETE
    loss: BLOCK_NOTE_BLOCK_DIDGERIDOO

# Symbols on the 3 Reels
symbols:
  dragon_egg:
    id: DRAGON_EGG
    name: '&5&l★ DRAGON EGG (MEGA JACKPOT) ★'
    display: DRAGON_EGG
    material: DRAGON_EGG
    weight: 2               # Lower weight = rarer
    multiplier_3: 200.0     # 3 matching = 200x bet!
    multiplier_2: 5.0       # 2 matching = 5x bet
    jackpot: true           # Triggers fireworks & server broadcast
    commands:
      - broadcast &5&l★ %player% has unleashed the DRAGON JACKPOT on Dragon Slots! ★
      - eco give %player% 50000

  nether_star:
    id: NETHER_STAR
    name: '&b&l★ NETHER STAR ★'
    display: NETHER_STAR
    material: NETHER_STAR
    weight: 5
    multiplier_3: 50.0
    multiplier_2: 3.0
    jackpot: false

  diamond:
    id: DIAMOND
    name: '&b&lDiamond'
    display: DIAMOND
    material: DIAMOND
    weight: 15
    multiplier_3: 10.0
    multiplier_2: 1.5
    jackpot: false

  gold:
    id: GOLD_INGOT
    name: '&e&lGold Ingot'
    display: GOLD_INGOT
    material: GOLD_INGOT
    weight: 30
    multiplier_3: 3.0
    multiplier_2: 1.0
    jackpot: false

  coal:
    id: COAL
    name: '&8&lLump of Coal (Loss)'
    display: COAL
    material: COAL
    weight: 50
    multiplier_3: 0.0
    multiplier_2: 0.0
    jackpot: false
```

---

## 🔍 Key Configuration Parameters

### 1. `weight` (Probability Weight)
* MegaCasino uses **Weighted Random Sampling** to determine reel outcomes.
* A symbol with `weight: 50` appears 25x more frequently than a symbol with `weight: 2`.
* Recommended weights:
  * Common losses/low payouts: `40` – `60`
  * Medium payouts: `15` – `25`
  * High payouts: `5` – `10`
  * Legendary Jackpots: `1` – `3`

### 2. `commands` (Physical Item & Console Rewards)
* You can execute multiple console commands upon winning:
  * `%player%`: Replaced with the winner's Minecraft username.
  * Example: `give %player% netherite_sword 1`
  * Example: `crate key give %player% legendary 1`

### 3. Reloading Changes
After saving your new `.yml` file in `/types/`, run:
```bash
/slots reload
```
The console will log:
```text
[MegaCasino] Loaded X slot machine templates in /types/.
```
You can now create in-game machines using your new template!
