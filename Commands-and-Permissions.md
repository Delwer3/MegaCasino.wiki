# Commands & Permissions Reference 📋

MegaCasino features clean, intuitive administrative and player commands. Aliases are provided in multiple languages (English and Spanish) for seamless integration.

---

## 🎰 Slot Machine Commands (`/slots`)

**Primary Command**: `/slots`  
**Aliases**: `/tragaperras`, `/megacasino`, `/casino3d`, `/slotmachine`

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/slots` | `casino.use` | Displays interactive help menu. |
| `/slots gui [player] [bet]` | `casino.use` | Opens the slot machine GUI menu (for virtual remote spins). |
| `/slots create <id> [cost]` | `casino.slots.admin` | Creates a 3D physical slot machine at your location using the `classic` template. |
| `/slots createvip <id> [cost]` | `casino.slots.admin` | Creates a 3D physical VIP slot machine at your location using the `vip` template. |
| `/slots types` | `casino.slots.admin` | Lists all modular templates available in `/types/` (e.g., cyber, nether, vault). |
| `/slots remove <id>` | `casino.slots.admin` | Permanently deletes a slot machine and cleans up all its display entities. |
| `/slots list` | `casino.slots.admin` | Lists all active slot machines, their worlds, and coordinates. |
| `/slots tp <id>` | `casino.slots.admin` | Teleports directly in front of the specified slot machine. |
| `/slots setcost <id> <cost>` | `casino.slots.admin` | Updates the spin cost for an existing machine on the fly. |
| `/slots setcustomeconomy` | `casino.slots.admin` | Sets the item in your hand as the server's global fallback currency. |
| `/slots settheme <id> <theme>`| `casino.slots.admin` | Changes the 3D block theme of a cabinet (classic, vip, nether, cyberpunk, emerald, pobre). |
| `/slots themes` | `casino.slots.admin` | Lists all available visual cabinet themes defined in `themes.yml`. |
| `/slots scale <crowns\|marquee> <value>` | `casino.slots.admin` | Dynamically resizes the floating crown or marquee text scale. |
| `/slots lang <en\|es\|zh\|fr\|ru\|de>` | `casino.admin` | Switches active server language immediately. |
| `/slots purge` | `casino.slots.admin` | Cleans up orphaned or duplicate Display Entities without deleting machine data. |
| `/slots reload` | `casino.admin` | Reloads all configurations, symbols, themes, and language files. |

---

## 🏦 3D ATM Kiosk Commands (`/atm`)

**Primary Command**: `/atm`  
**Aliases**: `/cajero`, `/banquitos`

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/atm` | `casino.atm.use` | Opens the interactive ATM banking GUI menu. |
| `/atm prices` | `casino.atm.use` | Shows the current buying and selling prices of casino chips. |
| `/atm create <id>` | `casino.atm.admin` | Spawns an interactive 3D ATM Kiosk at your location. |
| `/atm remove <id>` | `casino.atm.admin` | Removes an ATM Kiosk and cleans up its 3D entities. |
| `/atm list` | `casino.atm.admin` | Lists all active ATM Kiosks and their locations. |
| `/atm tp <id>` | `casino.atm.admin` | Teleports to the specified ATM Kiosk. |
| `/atm setprice <buy> [sell]` | `casino.atm.admin` | Updates default chip buy and sell prices in Vault money. |
| `/atm addeconomy <id> [name]`| `casino.atm.admin` | Registers the item in your hand as an official casino currency. |
| `/atm configeconomy` | `casino.atm.admin` | Opens the visual GUI editor to adjust currency prices, barter, and sales. |
| `/atm givechips <player> <amount>` | `casino.admin` | Gives official Casino Chips to a player. |
| `/atm givevipchips <player> <amount>` | `casino.admin` | Gives official VIP High-Roller Chips to a player. |

---

## 🎲 3D Casino Roulette Commands (`/roulette`)

**Primary Command**: `/roulette`  
**Aliases**: `/ruleta`, `/casinoroulette`, `/roulettetg`

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/roulette` | `casino.use` | Displays roulette commands and quick guide. |
| `/roulette value` | `casino.roulette.use` | Checks the casino valuation and multipliers of your held item. |
| `/roulette cashout` | `casino.roulette.use` | Cashes in your multiplied roulette winning item for Vault money ($). |
| `/roulette create <id>` | `casino.roulette.admin`| Spawns a physical 3D Roulette Table at your location. |
| `/roulette remove <id>` | `casino.roulette.admin`| Removes a roulette table and purges its 3D components. |
| `/roulette list` | `casino.roulette.admin`| Lists all registered roulette tables. |
| `/roulette tp <id>` | `casino.roulette.admin`| Teleports to a specific roulette table. |
| `/roulette setprice <price>` | `casino.roulette.admin`| Sets the exact base roulette value for the held item. |
| `/roulette setprice <material> <price>` | `casino.roulette.admin`| Sets the default base value for an entire material type. |
| `/roulette purge` | `casino.roulette.admin`| Cleans up duplicate 3D roulette displays. |
| `/roulette reload` | `casino.roulette.admin`| Reloads roulette configuration and `roulette_prices.yml`. |

---

## 💵 Cashier & Rewards Commands

### Cashier Desk (`/cajacanje` or `/cashier`)
* `/cashier open` — Opens the personal payout GUI.
* `/cashier claimall` — Automatically deposits all multiplied roulette items in inventory.
* `/cashier create <id>` — Creates an interactive 3D Cashier Desk teller (`casino.cashier.admin`).
* `/cashier remove <id>` — Deletes a Cashier Desk (`casino.cashier.admin`).
* `/cashier list` — Lists all active Cashier Desks (`casino.cashier.admin`).
* `/cashier tp <id>` — Teleports to a Cashier Desk (`casino.cashier.admin`).

### Reward Displays (`/rewardtg`)
* `/rewardtg create <id>` — Spawns a 3D floating showcase pedestal for trophy rewards (`casino.admin`).
* `/rewardtg remove <id>` — Deletes a reward display (`casino.admin`).
* `/rewardtg list` — Lists all reward displays (`casino.admin`).
* `/rewardtg tp <id>` — Teleports to a reward display (`casino.admin`).

---

## 🏆 Holographic Leaderboards Commands (`/casino`)

**Primary Command**: `/casino tops`  
**Aliases**: `/casinotops`, `/topscasino`

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/casino tops set <type> [id]` | `casino.admin` | Places a 3D Leaderboard podium at your location. |
| `/casino tops remove <id>` | `casino.admin` | Removes an active leaderboard. |
| `/casino tops list` | `casino.admin` | Lists all active leaderboards. |
| `/casino tops tp <id>` | `casino.admin` | Teleports to a leaderboard. |
| `/casino tops update` | `casino.admin` | Forces an immediate refresh of top statistics. |
| `/casino tops types` | `casino.admin` | Displays available leaderboard ranking categories. |

---

## 🛡️ Permission Hierarchy

MegaCasino provides granular permission nodes for servers utilizing LuckPerms:

```yaml
casino.admin:
  description: Grants full administrative control over all Casino 3D features.
  default: op
  children:
    casino.use: true
    casino.slots.admin: true
    casino.atm.admin: true
    casino.roulette.admin: true
    casino.cashier.admin: true

casino.use:
  description: Allows regular players to play all casino games.
  default: true
  children:
    casino.slots.use: true
    casino.atm.use: true
    casino.roulette.use: true
    casino.cashier.use: true
    casino.machine.*: true
```
