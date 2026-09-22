# 3D Interactive ATM Kiosks 🏦

The **3D ATM Kiosk** is a standalone financial terminal that bridges server economy, physical inventory items, and casino tokens. It allows players to buy chips, exchange chips back to server currency, or trade mineral ingots.

---

## 🏗️ 3D Model Architecture

When spawned, the ATM creates an interactive 3D kiosk containing:
* **ATM Marquee Sign**: Floating illuminated marquee banner.
* **Banking CRT Display**: High-resolution screen showing connection status and player account balance.
* **Card Slot & PIN Keypad**: Mechanical keypad and realistic credit card reader.
* **Cash / Chip Dispenser Tray**: Front opening where physical tokens drop out.

---

## 🕹️ Setting Up an ATM

### Creating an ATM
Look where you want the terminal to face and run:
```bash
/atm create bank_spawn
```

### Management Commands
* `/atm list` — Shows all active ATM kiosks.
* `/atm tp <id>` — Teleports in front of an ATM.
* `/atm remove <id>` — Permanently deletes an ATM and clears its display entities.

---

## 🖥️ The Interactive ATM Menu

When a player right-clicks an ATM kiosk (or runs `/atm`), the **ATM Bank Interface** opens:

### 1. Chip Purchase & Sale (Vault Currency)
* **Buy Chips**: Deducts Vault balance and deposits authentic, counterfeit-proof Casino Chips or VIP Chips into the player's inventory.
* **Sell Chips**: Trades physical chips from the player's inventory for server currency ($).

### 2. Mineral Barter & Exchange (Shopkeeper Style)
For survival or prison servers that do not rely exclusively on virtual currency, players can trade raw minerals directly:
* **Gold Ingots / Blocks** ➔ Casino Chips
* **Iron Ingots / Blocks** ➔ Casino Chips
* **Diamonds / Diamond Blocks** ➔ Casino Chips
* **Netherite Ingots / Blocks** ➔ VIP High-Roller Chips

### 3. Visual Currency Editor (`/atm configeconomy`)
Administrators can configure all custom tokens with an interactive GUI:
* Toggle purchasable on/off (ideal for event-only tokens).
* Adjust Vault prices by clicking (+10, +100, -10, -100).
* Open the **Item Trade Editor** to drag-and-drop the exact items players must provide to purchase tokens.
