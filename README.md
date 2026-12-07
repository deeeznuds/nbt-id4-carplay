# nbt-id4-carplay

Custom CarPlay for the BMW NBT (non-EVO, iDrive ID4) head unit, driven by a
Carlinkit CPC200-CCPA USB dongle.

## Contents

- `carplay/` — the compiled daemon, hardware decoder and HMI plugin binaries,
  plus the `manifest.json` used by the installer to verify them
  (`cpd_final` → `cpd`, `nbt_decoder8` → `nbt_decoder`, `NbtCarPlay_final.tar`
  → the `NbtCarPlay` plugin).
- `dist/` — the ready-to-run installer: `NbtCarPlayInstaller.exe` (Windows),
  `NbtCarPlayInstaller-mac.zip` (macOS, unzip to get `NbtCarPlayInstaller.app`).

## Before you install

1. SSH root access to the NBT and its root password. The installer does
   not set this up for you, see [Getting SSH access](#getting-ssh-access).
2. In BimmerCode, code the `HU_NBT` block:
   - `A4A_REMOTE_APPS` = aktiv
   - `REMOTE_HMI` = aktiv
   - `CONNECTED_DRIVE` = aktiv

   Without this the HMI will never load the CarPlay menu plugin. If, after
   installing and restarting the head, the CarPlay entry doesn't appear in
   Multimedia, check this coding first.
3. Connect your laptop to the car with an ENET cable, directly, no router.
   No manual IP setup needed — Windows/macOS self-assign a compatible
   address, and the head always answers at `169.254.199.99`.
4. Ignition/engine on, head unit fully booted (not mid-boot).

## Getting SSH access

The stock NBT does not accept SSH logins, so SSH has to be unlocked
(patched) once before you can install anything.

- How it was done on the developer's car: with FeatureInstaller. It can
  take several attempts. The last step sometimes reports errors even
  though SSH access was enabled, so try to connect (for example
  `ssh root@169.254.199.99`) before you assume it failed.
- Alternative method: the [Enable SSH guide on Bimmerfest](https://www.bimmerfest.com/threads/enable-ssh.1495527/)
  has also been successfully tested by a community member.
- Root password: it can be looked up in this forum thread:
  [SSH access guide (supramkv.com)](https://www.supramkv.com/threads/ssh-access-guide-supra-nbtevo-headunit.24190/).
  The thread is about the NBT Evo in the Toyota Supra; the root password
  is given there.

Unlocking SSH changes the head unit's configuration. As with everything
here, you do it at your own risk.

If you type commands on the head unit yourself: do not run
`/sbin/shutdown` there. On one car it left the head unit unable to start
until the car battery was disconnected. To restart the head unit, use
Restart NBT on the page or in the installer. The installer and this
project's programs never run that command.

## Running the installer

**Windows:** run `NbtCarPlayInstaller.exe`. It isn't code-signed, so
SmartScreen will warn about an unknown publisher — click "More info" →
"Run anyway".

**macOS:** unzip `NbtCarPlayInstaller-mac.zip`, then right-click
`NbtCarPlayInstaller.app` → "Open" (not a double-click) and confirm —
Gatekeeper blocks unsigned apps on a plain double-click.

Enter the head's root SSH password and press "Установить" (Install).

## What it does

1. Checks every payload file's SHA-256 against `manifest.json` before
   sending anything to the head.
2. Connects over SSH to `169.254.199.99`.
3. Read-only checks first, and aborts with **no changes** if any fail:
   head reports QNX, hardware manifest contains `NBT-B069`, `/fs/sda0` can
   be remounted read-write, `/var` is writable, required plugin libraries
   are present.
4. Backs up the current `cpd` to `cpd.prev` and the current plugin files
   to `NbtCarPlay_prev/` before overwriting anything.
5. Installs `cpd`, `nbt_decoder` and the plugin, sets the flags the daemon
   needs, clears any crash-loop stop flags left over from a previous
   install.
6. Tells you to restart the HMI (Multimedia → CarPlay → "Перезагрузить
   NBT", or let the car fall asleep on its own) — the HMI only scans for
   plugins at its own startup, so a running head won't pick up the plugin
   without this.

## If something goes wrong

- Don't experiment on the head yourself (no manual reboot via battery
  disconnect, no re-running random commands over SSH) — the installer's
  backup makes it recoverable, blind trial-and-error on the car is not.
- Rollback: run the installer again and choose "Откатить" (CLI:
  `--cli rollback`) — restores `cpd` and the plugin from the backups made
  during install.
- Kill switch: "Отключить" / `--cli disable` turns CarPlay off without
  touching any files; "Включить" / `--cli enable` turns it back on.
- CarPlay menu entry missing after restart → re-check the BimmerCode
  coding above (`/dev/shmem/cpd-plugin.log` appearing after restart is the
  installer's signal that the plugin loaded).
- Anything else: open an issue here with what you did and what you saw —
  don't guess further on the car.

## License

Noncommercial use only — see `LICENSE` (PolyForm Noncommercial 1.0.0).
Forking, modifying and sending pull requests back are welcome; reselling
the software is not permitted.
