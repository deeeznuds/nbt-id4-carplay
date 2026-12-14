# nbt-id4-carplay

Custom CarPlay for the BMW NBT (non-EVO, iDrive ID4) head unit, driven by a
Carlinkit CPC200-CCPA USB dongle.

## Contents

- `dist/` — the ready-to-run installer: `NbtCarPlayInstaller.exe` (Windows),
  `NbtCarPlayInstaller-mac.zip` (macOS, unzip to get `NbtCarPlayInstaller.app`).
  **This is the only file most people need to download** — the daemon,
  decoder and plugin are built in.
- `carplay/` — the same daemon, hardware decoder and HMI plugin binaries
  on their own, plus the `manifest.json` used to verify them
  (`cpd_final` → `cpd`, `nbt_decoder8` → `nbt_decoder`, `NbtCarPlay_final.tar`
  → the `NbtCarPlay` plugin) — only needed for the manual/advanced
  install below.

## Source

- [nbt-toolchain](https://github.com/deeeznuds/nbt-toolchain) — the QNX
  cross-compilation toolchain used to build `cpd`/`nbt_decoder`.
- [nbt-next-carplay](https://github.com/deeeznuds/nbt-next-carplay) — the
  daemon/plugin source this repo's binaries are built from.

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

That's it — the daemon, decoder and plugin are built into this file, no
other downloads needed. Enter the head's root SSH password and press
"Установить" (Install). The installer restarts the HMI automatically
when it's done — no need to wait for the car to sleep.

## Advanced: manual install (plain SSH, no installer)

For a Windows `cmd.exe` fallback verified on an NBT where `wc` and `sync`
are missing and `tar`/`appreset` cannot start, see
[Windows fallback](docs/WINDOWS-FALLBACK.md). It also covers payload
verification, backup/rollback and factory Bluetooth troubleshooting.

All commands run on your Mac/Linux machine. First set the head's address
once in your shell:

```
export NBT=root@<HEAD_IP>
```

`<HEAD_IP>` is the head's address on the ENET network (`169.254.199.99`
unless you've changed it). If you have an alias for the head in
`~/.ssh/config`, you can put that in `NBT` instead. Files referenced
below are `carplay/cpd_final`, `carplay/nbt_decoder8`,
`carplay/NbtCarPlay_final.tar` from this repo.

Head rules:
- Don't start a second `cpd` — `slay cpd` first.
- Don't stop a running `nbt_decoder` (`slay`/`KILL` on it reboots the
  head).
- Don't use `shutdown -S reboot` or `mmecli` over SSH.
- Don't unpack the plugin on top of an already-unpacked one, and don't put
  a second folder with a manifest inside `Plugins`.
- Before writing to the head: `mount -uw /fs/sda0`.

### 1. Preflight check (changes nothing)

```
ssh "$NBT" 'uname -a; grep -l NBT-B069 /fs/sda0/info/manifest_*.xml; ls -l /fs/sda0/lib/libusbdi.so.2 /opt/sys/bin/WalControl /opt/sys/lib/liba2i_client.so /opt/sys/lib/libsys_dsi_colibry.so.3; ls -l /fs/sda0/carplay /var/opt/hmi/data/rw/Plugins/NbtCarPlay'
```

### 2. Writable partition and target folder

```
ssh "$NBT" 'mount -uw /fs/sda0 && mkdir -p /fs/sda0/carplay'
```

### 3. Daemon

```
ssh "$NBT" 'cat > /fs/sda0/carplay/cpd.new && chmod 755 /fs/sda0/carplay/cpd.new' < carplay/cpd_final
ssh "$NBT" 'ls -l /fs/sda0/carplay/cpd.new'
ssh "$NBT" 'slay cpd; sleep 1; [ -e /fs/sda0/carplay/cpd ] && cp -p /fs/sda0/carplay/cpd /fs/sda0/carplay/cpd.prev; mv -f /fs/sda0/carplay/cpd.new /fs/sda0/carplay/cpd'
```

The size in `ls -l` should match the local `carplay/cpd_final` file's
size.

### 4. Decoder

```
ssh "$NBT" 'cat > /fs/sda0/carplay/nbt_decoder.new && chmod 755 /fs/sda0/carplay/nbt_decoder.new' < carplay/nbt_decoder8
ssh "$NBT" 'cd /fs/sda0/carplay && { [ ! -e nbt_decoder ] || mv nbt_decoder nbt_decoder.old; } && mv nbt_decoder.new nbt_decoder && ls -l nbt_decoder nbt_decoder.old'
```

The new decoder takes effect after the head restarts.

### 5. Plugin

```
ssh "$NBT" 'rm -rf /var/opt/hmi/data/rw/NbtCarPlay_new && mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_new && cd /var/opt/hmi/data/rw/NbtCarPlay_new && cat > p.tar && tar xf p.tar && rm p.tar && ls -l' < carplay/NbtCarPlay_final.tar
ssh "$NBT" 'cd /var/opt/hmi/data/rw && mkdir -p Plugins/NbtCarPlay NbtCarPlay_prev && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do { [ ! -e Plugins/NbtCarPlay/$f ] || mv Plugins/NbtCarPlay/$f NbtCarPlay_prev/$f; } && mv NbtCarPlay_new/$f Plugins/NbtCarPlay/$f || break; done; ls -l Plugins/NbtCarPlay'
```

### 6. Flags

```
ssh "$NBT" 'touch /var/carplay_f6; rm -f /var/carplay_off /var/carplay_bootcnt /var/carplay_hwfail /var/carplay_noasrc; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && rm -f off nostart noauto nopdc boots; ls -l /var/carplay_f6'
```

### 7. Apply

The HMI only reads plugins at its own startup, so restart it right away
instead of waiting for the car to sleep:

```
ssh "$NBT" 'sync; /opt/car/bin/OnOffDSICommander appreset'
```

If that doesn't work: Multimedia → CarPlay → "Перезагрузить NBT" in the
head's menu (if that entry already exists), or turn the car off and let
the head fall asleep (~30 minutes) on a first-time install where it
doesn't exist yet.

### 8. Check after restart

```
ssh "$NBT" 'cat /dev/shmem/cpd-plugin.log; tail -30 /var/carplay.log; ls /var/carplay_off'
```

The plugin log should contain the line `cpd started from the plugin`.
`/var/carplay_off` should not exist.

Stop the daemon by hand: `ssh "$NBT" 'slay cpd'`

### Rollback

```
ssh "$NBT" 'cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do mv Plugins/NbtCarPlay/$f NbtCarPlay_new/$f && mv NbtCarPlay_prev/$f Plugins/NbtCarPlay/$f || break; done; ls -l Plugins/NbtCarPlay'
ssh "$NBT" 'mount -uw /fs/sda0 && { slay cpd; sleep 1; cp /fs/sda0/carplay/cpd.prev /fs/sda0/carplay/cpd; }'
```

After rolling back the plugin, the head needs a restart as in step 7.

Disable CarPlay without removing anything: `ssh "$NBT" 'touch /var/carplay_off'`.
Re-enable: `ssh "$NBT" 'rm /var/carplay_off /var/carplay_bootcnt'`.

### Not verified

- Step 5 with `mkdir -p Plugins/NbtCarPlay` (installing onto a head with
  no existing plugin) and the decoder swap via `.new` are verified by
  logic only, not run end-to-end exactly as written.
- Installing on a clean head with no `customer.sh` hasn't been tested.
  It isn't needed: the plugin starts the daemon itself.
- Coding the `HU_NBT` block (`A4A_REMOTE_APPS`, `REMOTE_HMI`,
  `CONNECTED_DRIVE` = `aktiv`) is done by the user before install. It
  isn't checked from the head.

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
6. Restarts the HMI itself (`sync; /opt/car/bin/OnOffDSICommander
   appreset` over SSH) so the new plugin loads immediately — the HMI only
   scans for plugins at its own startup, and you don't have to wait for
   the car to sleep.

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
