# Panasonic Lumix DMC-TZ20 / DMC-ZS10 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-TZ20 / DMC-ZS10
- **SoC / CPU**: Venus Engine FHD (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `TZ20_V12.bin` (v1.20, `24280576` bytes / `0x1727e00`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `d0b9b2dd1a03c48dafd84e09758dda18` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `0949d8bf4b9127ec3d82894d6eb2da4e4afe4935faa335e5800a318e22bed047`
- **SDRAM Load Address (VMA)**: `0x7b600000`
- **Ghidra 12.2 C Decompilation**: **17 256 functions** (**99.87% clean**, 708 602 lines, 16.92 MB) in `decompiled/tz20_program_all.c`

---

## 2. Partition Table (17 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x7800` (30 KB) | `0x00000000` |
| `01` | `program` | `0x7e00` | `0x720000` (7296 KB) | `0x00080000` |
| `02` | `storage` | `0x727e00` | `0x0` (0 KB) | `0x00880000` |
| `03` | `eep_ow_a` | `0x727e00` | `0x2000` (8 KB) | `0x00880000` |
| `04` | `eep_ow_b` | `0x729e00` | `0x2000` (8 KB) | `0x008a0000` |
| `05` | `eep_adj` | `0x72be00` | `0x3000` (12 KB) | `0x008c0000` |
| `06` | `eep_fix` | `0x72ee00` | `0x5000` (20 KB) | `0x008c3000` |
| `07` | `history` | `0x733e00` | `0x20000` (128 KB) | `0x008e0000` |
| `08` | `opedata` | `0x753e00` | `0x28000` (160 KB) | `0x00900000` |
| `09` | `osdover` | `0x77be00` | `0x3c0000` (3840 KB) | `0x00940000` |
| `10` | `osddata` | `0xb3be00` | `0x1f8000` (2016 KB) | `0x00d00000` |
| `11` | `packfile` | `0xd33e00` | `0x580000` (5632 KB) | `0x00fc0000` |
| `12` | `ninsho_fc1` | `0x12b3e00` | `0x4000` (16 KB) | `0x016e0000` |
| `13` | `ninsho_fc2` | `0x12b7e00` | `0x1c000` (112 KB) | `0x01700000` |
| `14` | `web_uploade` | `0x12d3e00` | `0x400000` (4096 KB) | `0x01740000` |
| `15` | `frame_pack` | `0x16d3e00` | `0x50000` (320 KB) | `0x02b40000` |
| `16` | `avchd_info` | `0x1723e00` | `0x4000` (16 KB) | `0x02ba0000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: TZ20 v1.20 ===
Partitions: 17
Program VMA (detected): 0x7b600000
Free Code Cave (0xFF) : 0x717698..0x71ffff (34.4 KB)
  DMC-          -> 0xff10:"DMC-TZ20"
  .upd          -> 0x595a15:"A:\\TZ20e.upd", 0x595a21:"A:\\TZ20.upd"
  .AHX          -> 0x595a2b:"\\TZ20.AHX", 0x595a36:"\\TZ20E.AHX"
  FIRMWARE.BIN  -> 0x531cd9:"B:\\FIRMWARE.BIN", 0x531ce9:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x531cbb:"{B:\\ROMDATA.BIN", 0x531cca:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x51663f:"{{B:\\SETUP.ADJ", 0x51664d:"A:\\SETUP.ADJ"
  .RW2          -> 0x559780:".RW2", 0x595b38:".RW2"
  .RAW          -> 0x559786:".RAW", 0x595b32:".RAW"
  AVCHD         -> 0x4fa0d9:"Lumix.AVCHD.DSC.", 0x4fa2e4:"k{AVCHD_ROOT", 0x4fa9c9:"{\\PRIVATE\\AVCHD"
OSD Magic / Battery   : 0x204c4446 / lockout @ not found
```
