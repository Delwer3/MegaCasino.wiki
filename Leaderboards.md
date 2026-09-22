# 3D Holographic Leaderboards (Tops) 🥇

MegaCasino includes high-performance **3D Holographic Leaderboards** with floating podiums, holographic text, and genuine player skull heads showing skin textures of top casino high-rollers.

---

## 🏆 Supported Ranking Categories

| Category Type | Description | Unit Displayed |
| :--- | :--- | :--- |
| `slots_ganancias` | Total chips/winnings earned on 3D slot machines. | 🪙 Chips |
| `fichas_canjeadas`| Total money ($) cashed out from casino games. | $ Vault Balance |

---

## 🕹️ Setting Up a Leaderboard

### Creating a Podium
Stand where you want the center of the leaderboard to appear:
```bash
/casino tops set slots_ganancias top_slots
```

### Management Commands
* `/casino tops list` — Lists all active leaderboards.
* `/casino tops tp <id>` — Teleports in front of a leaderboard.
* `/casino tops remove <id>` — Permanently deletes a leaderboard.
* `/casino tops update` — Forces an instant recalculation of player rankings.

---

## 🌟 Visual Features

* **3D Step Podium**: Multi-level block pedestal with Gold (1st), Iron (2nd), and Copper (3rd) medal accents.
* **Player Head Displays**: Automatically retrieves and renders the authentic player skin head of top rankers using Paper 1.20+ PlayerProfile API.
* **Automatic Periodic Refresh**: Leaderboards update periodically in the background without causing server tick lag or I/O stutters.
