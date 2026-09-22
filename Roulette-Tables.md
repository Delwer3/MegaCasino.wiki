# 3D Casino Roulette Tables 🎲

The **3D Casino Roulette** is an extraordinary high-stakes game where players can bet **ANY** item from their inventory (swords, armor, minerals, crate keys, or custom items) on **RED** or **BLACK**.

---

## 🏗️ 3D Table Design

The roulette table is constructed in real 3D space:
* **Felted Table Base**: Dark green gaming felt surface.
* **Center Roulette Wheel**: Mechanical rotating center bowl that spins with realistic physics.
* **Color Selection Buttons**: Physical Red and Black buttons at the front and back of the table.
* **Holographic Bet Indicator**: Dynamic floating text showing the active bet, multiplier (x2, x4, x8, x16...), and current monetary cash-out value.

---

## 🕹️ Setting Up a Table

1. Stand at the desired table position and execute:
   ```bash
   /roulette create table_1
   ```
2. The table spawns facing your orientation.

---

## 🎲 How Roulette Works (Player Guide)

1. **Place Bet**: Hold any item in your main hand and **Right-Click** the center of the roulette table. The item appears floating inside the roulette wheel.
2. **Choose Color**:
   * Click the **RED Button (x2)**, or
   * Click the **BLACK Button (x2)**.
3. **The Spin**: The wheel spins rapidly with realistic acoustic clicking sound effects, slowing down until it lands on Red, Black, or Zero (House Green).
4. **Outcome**:
   * **WIN (2x Multiplier)**: The item remains in the wheel with its valuation doubled (`x2`). The player can:
     * Click the item to withdraw it and cash it in, OR
     * Keep betting to double again (`x4`, `x8`, `x16`, `x32`...)!
   * **LOSS (0x)**: The item detonates with smoke and is consumed by the house!

---

## 💰 Item Valuation & Price System

Roulette automatically calculates base values for items based on:
1. **Material Type**: Pre-configured in `roulette_prices.yml` (e.g. Diamond = $25, Netherite Ingot = $150, Elytra = $600).
2. **Enchantments**: Extra value per enchantment tier.
3. **Manual Overrides**: Administrators can assign exact values to any held item or material:
   * By Held Item: `/roulette setprice 5000`
   * By Material: `/roulette setprice NETHERITE_SWORD 1200`

---

## 💵 Cashing In Roulette Winnings

When a player wins spins on the roulette, the item accumulates value stored securely in its PDC metadata. Players can cash out in two convenient ways:

1. **Command**:
   ```bash
   /roulette cashout
   ```
   * Deposits the accumulated winnings directly into the player's Vault balance and removes the winning item.
2. **3D Cashier Desk (`/cajacanje`)**:
   * Players can visit the physical Cashier counter at the casino and click **Claim All** to cash out multiple winning items in one click.
