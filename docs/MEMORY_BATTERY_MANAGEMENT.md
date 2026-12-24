# MEMORY_BATTERY_MANAGEMENT.md
# Memory & Battery Management for On‑Device Expert Models

## The Biggest Risk
Loading multiple large AI models into RAM at the same time is extremely destructive:
1. It consumes massive amounts of RAM
2. It causes thermal throttling
3. It rapidly drains the device battery
4. The operating system may kill your app entirely to free memory

## The Golden Rules
✅ **Only ONE expert model is ever loaded into active RAM at any single moment.**
✅ **Unload the previous model completely BEFORE loading the new specialist.**
✅ **Unload idle models after a period of inactivity.**
✅ **Listen for system low‑memory warnings and immediately free all AI resources.**
✅ **Keep tiny embeddings / classification models resident only if they are negligible in size.**

## Battery Efficiency
Loading a model from disk has a small, one‑time energy cost.
**Leaving a model continuously resident in RAM, ready to generate, is the expensive part.**
Unloading immediately after use preserves battery life for the user.
