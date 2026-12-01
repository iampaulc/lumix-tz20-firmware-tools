# Panasonic Lumix DMC-TZ20 / DMC-ZS10 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (17 256 functions / 708 602 lines of C)** for the **Panasonic Lumix DMC-TZ20 / DMC-ZS10** (Venus Engine FHD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `d0b9b2dd1a03c48dafd84e09758dda18`.
  - Roundtrip verified: `SHA-256 = 0949d8bf4b9127ec3d82894d6eb2da4e4afe4935faa335e5800a318e22bed047`.
- **Full C Decompilation Included (`decompiled/tz20_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x7b600000`** (`mn10300:LE:32:default`).
  - **17 256 functions** decompiled (**99.87% clean**, **708 602 lines of C**, ~16.92 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 17 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/tz20_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x7b600000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 17 extracted partitions + `partitions.json` |
| `TZ20_V12.bin` / `TZ20_V12_DECRYPTED.bin` | Official & decrypted v1.20 firmware images |
| `TZ20_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info TZ20_V12.bin
node lumix_fw_tool.mjs decrypt TZ20_V12.bin TZ20_V12_DECRYPTED.bin
node lumix_fw_tool.mjs scan TZ20_V12_DECRYPTED.bin
node lumix_fw_tool.mjs unpack TZ20_V12_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack TZ20_V12_DECRYPTED.bin decrypted_partitions TZ20_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt TZ20_MOD_DEC.bin TZ20_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin tz20_program.elf auto
```
