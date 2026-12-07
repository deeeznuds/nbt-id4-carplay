# nbt-id4-carplay

Custom CarPlay for the BMW NBT (non-EVO, iDrive ID4) head unit, driven by a
Carlinkit CPC200-CCPA USB dongle.

## Contents

- `carplay/` — the compiled daemon, hardware decoder and HMI plugin binaries,
  plus the `manifest.json` used by the installer to verify them
  (`cpd_final` → `cpd`, `nbt_decoder8` → `nbt_decoder`, `NbtCarPlay_final.tar`
  → the `NbtCarPlay` plugin).
- `carplay-installer/` — a self-service installer (GUI + CLI) that pushes
  the files above onto a head unit over ENET/SSH, with preflight checks,
  automatic backup, rollback and a kill switch. See
  `carplay-installer/README.md` for usage.

## License

Noncommercial use only — see `LICENSE` (PolyForm Noncommercial 1.0.0).
Forking, modifying and sending pull requests back are welcome; reselling
the software is not permitted.
