# 3D Physical Slot Machines 🎰

MegaCasino brings authentic, arcade-grade slot machine cabinets directly into Minecraft worlds using Vanilla 1.20+ Display Entities. No client mods, texture packs, or resource packs are needed.

---

## 🏗️ Anatomy of a 3D Cabinet

Each slot machine is dynamically constructed with precise sub-block mathematical vectors:

1. **Pedestal & Main Cabinet**: Heavy lower base and side frame walls built with solid textured blocks.
2. **Backlit Screen & Reel Matrix**: Three mechanical reels with 3D floating symbols that spin at variable velocity.
3. **Mechanical Lever & Pivot Base**: A physical lever on the right side of the cabinet that pulls down smoothly when clicked and snaps back up on reel stop.
4. **Marquee & Holographic Crown**: Top header displaying the machine name, bet price, dynamic win indicators, and celebratory animated crowns.
5. **Interactive Controls**: Right-click the lever or button to spin; Shift + Right-Click to open the paytable GUI.

---

## 🕹️ In-Game Management

### 1. Spawning a Machine
Stand in the exact position and face the direction where you want the cabinet placed:

* **Classic Cabinet (Standard Bets)**:
  ```bash
  /slots create classic_1 1.0
  ```
* **VIP High-Roller Cabinet (Special Stakes)**:
  ```bash
  /slots createvip vip_1 5.0
  ```

### 2. Changing Themes
MegaCasino features 6 built-in aesthetic themes. You can change any cabinet's theme on the fly:
```bash
/slots settheme <id> <theme>
```
* **Available Themes**:
  * `classic` — Las Vegas Black & Gold (Black Concrete, Gold Blocks, Yellow Glow)
  * `vip` — Amethyst High-Roller (Crying Obsidian, Amethyst, Magenta Glow)
  * `nether` — Nether Fury (Crimson Hyphae, Quartz, Netherite, Fire Glow)
  * `cyberpunk` — Neon Cyberpunk 2077 (Cyan Concrete, Sea Lanterns, Cyan Glow)
  * `emerald` — Emerald Royale (Polished Deepslate, Emeralds, Green Glow)
  * `pobre` — Rustic Wooden Cabinet (Coarse Dirt, Cobblestone, Hay, White Glow)

### 3. Adjusting Payout & Spin Cost
Change how many chips or Vault currency the machine charges per spin:
```bash
/slots setcost <id> 50.0
```

### 4. Teleporting & Removing
* **Teleport**: `/slots tp <id>`
* **Delete Machine**: `/slots remove <id>` (safely deletes configuration and purges all cabinet entities).

---

## ⚙️ Gameplay Mechanics

### Pulling the Lever
* When a player right-clicks the cabinet or mechanical lever, MegaCasino checks if the player has sufficient funds.
* If successful, the spin fee is deducted, the mechanical lever pulls down 35 degrees, and the reels begin spinning with authentic clicking sound effects.

### Paytable Inspection
* Players can **Shift + Right-Click** any slot machine cabinet to open the visual **Paytable GUI**.
* Displays each symbol's chance weight, 3x matching payout, 2x matching payout, and Jackpots.

### Trap Symbols (0x Dynamite)
* On standard classic machines, the `TNT` symbol acts as a trap item:
  * Award: **0x Payout**.
  * Effects: Smoke clouds detonate, blast sound triggers, and the player is knocked back 2 blocks!

### The Legendary Jackpot (100x+)
* When 3 matching Jackpot symbols (e.g. Nether Stars or Totems) align:
  1. Golden fireworks burst into the sky.
  2. The server plays a triumphant musical fanfare to all nearby players.
  3. Server-wide broadcast announcement in chat with sound effects.
  4. Instant prize delivery (or console reward command execution).
