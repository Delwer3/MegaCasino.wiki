# FAQ & Troubleshooting ❓

Here are solutions to the most frequently asked questions and troubleshooting scenarios.

---

## ❓ Frequently Asked Questions

### 1. What if a slot machine is located in a world that loads late (like Multiverse or SuperiorSkyblock)?
MegaCasino features an automatic **Pending World Listener**. If a machine or ATM is located in a custom world that hasn't loaded yet during boot, MegaCasino holds it in a pending queue and automatically initializes the 3D displays the moment `WorldLoadEvent` triggers!

### 2. Can players cheat or forge casino chips on an anvil?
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
