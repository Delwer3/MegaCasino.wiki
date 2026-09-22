# FAQ & Troubleshooting ❓

Here are solutions to the most frequently asked questions and troubleshooting scenarios.

---

## ❓ Frequently Asked Questions

### 1. Do players need to install a resource pack or client mod?
**No.** MegaCasino uses 100% vanilla Minecraft **BlockDisplay**, **ItemDisplay**, and **TextDisplay** entities introduced in modern Minecraft (1.19.4+ / 1.20+). Everything renders natively on any unmodified Minecraft client.

### 2. What happens when a player restarts the server? Do machines duplicate?
**No.** All display entities in MegaCasino are spawned with `setPersistent(false)` and managed via deterministic in-memory session registries. Upon server reload or restart, old runtime entities are cleanly purged and rebuilt from config without creating phantom or duplicate blocks.

### 3. What if a slot machine is located in a world that loads late (like Multiverse or SuperiorSkyblock)?
MegaCasino features an automatic **Pending World Listener**. If a machine or ATM is located in a custom world that hasn't loaded yet during boot, MegaCasino holds it in a pending queue and automatically initializes the 3D displays the moment `WorldLoadEvent` triggers!

### 4. Can players cheat or forge casino chips on an anvil?
**No.** Every official Casino Chip is tagged with internal cryptographic PDC (PersistentDataContainer) byte metadata. Renaming an item on an anvil does not add this PDC signature, so counterfeit items will be rejected by all machines and ATMs.

---

## 🔧 Troubleshooting

### "License activation error" on startup
* **Cause**: The server could not reach the Cloudflare licensing network or no license is present in `config.yml`.
* **Solution**:
  1. Verify your server has outbound HTTPS access (port 443).
  2. If you downloaded from BuiltByBit, check `plugins/MegaCasino/config.yml` to verify that `license:` contains your key.
  3. If you need to reset IPs or check license status, visit the official support channel.

### "Economy hooked with Vault, but no provider found"
* **Cause**: You have Vault installed, but no economy provider (like EssentialsX, CMI, or EconomyEngine).
* **Solution**: Install an economy provider like EssentialsX, or switch `mode: "CHIP"` in `config.yml` to use physical casino tokens.

### Duplicate display cleanup
* If you accidentally duplicated entities with external world backup tools, simply run:
  ```bash
  /slots purge
  /roulette purge
  ```
  This immediately removes all orphaned floating displays without affecting your saved machines.
