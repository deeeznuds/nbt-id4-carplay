# Windows fallback when NBT installer helpers fail

This fallback was used on a BMW X6 F16 with NBT-B069, QNX 6.5.0 x86, software `NBT_M15392A` and I-level `F025-21-07-550`. It is a compatibility report, not a guarantee for another head unit or software level.

Use it when the packaged installer stops because `wc` or `sync` is unavailable, or `tar`/`appreset` cannot start. Do not reinstall a working CarPlay setup.

The stock SSH server may require these client options:

```bat
set NBT=root@169.254.199.99
set SSHOPT=-o "HostKeyAlgorithms=+ssh-rsa" -o "MACs=+hmac-sha1"
```

These options affect only connections made with `%SSHOPT%`; they do not change the Windows SSH configuration.

## Safety

- Keep the Carlinkit adapter disconnected during installation.
- Do not start a second `cpd`; stop it before replacing the daemon as shown below.
- Do not stop `nbt_decoder` with `slay` or KILL.
- Do not run `/sbin/shutdown`, `shutdown -S reboot` or `mmecli`.
- Do not retry the whole installer after a write error. First inspect which files were written and which were activated.
- Run these commands in `cmd.exe`, not PowerShell. The `<` redirection sends the local file to remote `cat` without depending on `scp` or SFTP.
- Back up the current coding as described in the main README. File backups are included in the activation commands below.

Run all local commands from the repository root.

## 1. Verify payloads and preflight

Display the expected hashes and calculate the local hashes before uploading anything:

```bat
type carplay\manifest.json
certutil -hashfile carplay\cpd_final SHA256
certutil -hashfile carplay\nbt_decoder8 SHA256
certutil -hashfile carplay\NbtCarPlay_final.tar SHA256
dir carplay\cpd_final carplay\nbt_decoder8 carplay\NbtCarPlay_final.tar
```

Stop unless every SHA-256 value matches `carplay/manifest.json`. Keep the local file sizes for comparison with the remote `ls -l` output.

```bat
ssh %SSHOPT% %NBT% "uname -a; grep -l NBT-B069 /fs/sda0/info/manifest_*.xml; ls -l /fs/sda0/lib/libusbdi.so.2 /opt/sys/bin/WalControl /opt/sys/lib/liba2i_client.so /opt/sys/lib/libsys_dsi_colibry.so.3; ls -l /fs/sda0/carplay /var/opt/hmi/data/rw/Plugins/NbtCarPlay"
```

Stop if QNX, the architecture or the hardware identification differs. Missing CarPlay paths are expected on a clean head unit.

## 2. Daemon and decoder without wc

Upload to temporary names without activating the files:

```bat
ssh %SSHOPT% %NBT% "mount -uw /fs/sda0 && mkdir -p /fs/sda0/carplay"
ssh %SSHOPT% %NBT% "cat > /fs/sda0/carplay/cpd.new" < carplay\cpd_final
ssh %SSHOPT% %NBT% "cat > /fs/sda0/carplay/nbt_decoder.new" < carplay\nbt_decoder8
ssh %SSHOPT% %NBT% "ls -l /fs/sda0/carplay/cpd.new /fs/sda0/carplay/nbt_decoder.new"
```

Compare both sizes with the local `dir` output. Do not activate a partial upload. `ls -l` replaces only the missing `wc -c` size check; it does not replace the SHA-256 verification above.

If both sizes match, stop the old daemon, preserve any existing daemon and activate the new one:

```bat
ssh %SSHOPT% %NBT% "slay cpd; sleep 1; cd /fs/sda0/carplay && { [ ! -e cpd ] || cp -p cpd cpd.prev; } && chmod 755 cpd.new && mv -f cpd.new cpd && ls -l cpd"
```

Preserve any existing decoder and activate the uploaded one without stopping the running decoder:

```bat
ssh %SSHOPT% %NBT% "cd /fs/sda0/carplay && { [ ! -e nbt_decoder ] || mv -f nbt_decoder nbt_decoder.old; } && chmod 755 nbt_decoder.new && mv -f nbt_decoder.new nbt_decoder && ls -l nbt_decoder"
```

On a clean head unit, `slay cpd` may report that no process was found and no backup will be created. The replacement decoder takes effect after the head restarts.

## 3. Plugin without tar on the head unit

Extract `carplay/NbtCarPlay_final.tar` on Windows into `carplay\plugin`, for example:

```bat
mkdir carplay\plugin
tar -xf carplay\NbtCarPlay_final.tar -C carplay\plugin
dir carplay\plugin
```

The directory must contain exactly:

```text
NbtCarPlay.manifest
NbtCarPlay.xml
NbtCarPlay_ALL_Images.zip
NbtCarPlay_ALL_Texts.zip
libNbtCarPlay.so
```

Create separate staging, active and backup directories:

```bat
ssh %SSHOPT% %NBT% "rm -rf /var/opt/hmi/data/rw/NbtCarPlay_new; mkdir -p /var/opt/hmi/data/rw/NbtCarPlay_new /var/opt/hmi/data/rw/Plugins/NbtCarPlay /var/opt/hmi/data/rw/NbtCarPlay_prev"
```

Upload the five files individually:

```bat
ssh %SSHOPT% %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay.manifest" < carplay\plugin\NbtCarPlay.manifest
ssh %SSHOPT% %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay.xml" < carplay\plugin\NbtCarPlay.xml
ssh %SSHOPT% %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay_ALL_Images.zip" < carplay\plugin\NbtCarPlay_ALL_Images.zip
ssh %SSHOPT% %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay_ALL_Texts.zip" < carplay\plugin\NbtCarPlay_ALL_Texts.zip
ssh %SSHOPT% %NBT% "cat > /var/opt/hmi/data/rw/NbtCarPlay_new/libNbtCarPlay.so" < carplay\plugin\libNbtCarPlay.so
```

Check all five remote sizes against the local `dir carplay\plugin` output:

```bat
ssh %SSHOPT% %NBT% "ls -l /var/opt/hmi/data/rw/NbtCarPlay_new"
```

Only after a complete match, set the modes and activate the files:

```bat
ssh %SSHOPT% %NBT% "chmod 644 /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay.manifest /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay.xml /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay_ALL_Images.zip /var/opt/hmi/data/rw/NbtCarPlay_new/NbtCarPlay_ALL_Texts.zip; chmod 755 /var/opt/hmi/data/rw/NbtCarPlay_new/libNbtCarPlay.so"
ssh %SSHOPT% %NBT% "cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e Plugins/NbtCarPlay/$f ]; then mv -f Plugins/NbtCarPlay/$f NbtCarPlay_prev/$f; fi; mv NbtCarPlay_new/$f Plugins/NbtCarPlay/$f || exit 1; done"
```

If activation fails partway through, do not repeat it. Inspect `NbtCarPlay_new`, `NbtCarPlay_prev` and `Plugins/NbtCarPlay`, then use the rollback section if needed.

## 4. Flags and verification

```bat
ssh %SSHOPT% %NBT% "touch /var/carplay_f6; rm -f /var/carplay_off /var/carplay_bootcnt /var/carplay_hwfail /var/carplay_noasrc; cd /var/opt/hmi/data/rw/Plugins/NbtCarPlay && rm -f off nostart noauto nopdc boots"
ssh %SSHOPT% %NBT% "ls -l /var/opt/hmi/data/rw/Plugins/NbtCarPlay; ls -l /var/carplay_f6; if [ -e /var/carplay_off ]; then echo CARPLAY_OFF_PRESENT; else echo CARPLAY_OFF_ABSENT; fi"
```

An empty `/var/carplay_f6` is expected. `/var/carplay_off` must be absent. Do not add `sync` on a head unit where it is unavailable.

## 5. Apply when appreset cannot start

On the verified head unit, `/opt/car/bin/OnOffDSICommander appreset` failed to start because `libsocket.so.3` could not be loaded. Repeating it did not help.

For a first installation, let the head unit sleep instead:

1. Turn the car off.
2. Disconnect ENET, USB media and the Carlinkit adapter.
3. Lock the car and leave it undisturbed for about 35–40 minutes.
4. Start the car and let iDrive boot completely.
5. Check Multimedia → CarPlay before connecting the adapter.

After the sleep cycle:

```bat
ssh %SSHOPT% %NBT% "cat /dev/shmem/cpd-plugin.log; tail -30 /dev/shmem/cpd.log; if [ -e /var/carplay_off ]; then echo CARPLAY_OFF_PRESENT; else echo CARPLAY_OFF_ABSENT; fi"
```

Expected evidence includes `cpd started from the plugin`, a successful decoder start and `CARPLAY_OFF_ABSENT`.

## 6. Factory Bluetooth during calls

The iPhone talks to the Carlinkit adapter, not to the head unit's own Bluetooth. On the verified car, disabling a parallel factory BMW Bluetooth connection resolved the observed call and microphone conflicts. This single configuration does not establish that factory Bluetooth causes the same problem on every NBT.

If similar conflicts occur, disconnect only the factory BMW connection. To prevent it from reconnecting, either disable Bluetooth on the NBT or forget only the factory BMW device on the iPhone. Keep Bluetooth and Wi-Fi enabled on the iPhone and do not remove the AutoKit pairing.

Disabling Bluetooth on the NBT affects every phone paired with the factory head unit. It does not disable the Carlinkit adapter's own Bluetooth or Wi-Fi.

## 7. Rollback after a failed update

Use these commands only to revert files replaced by this guide. They restore a backup where one exists; on a clean installation they remove the newly activated file. The rollback commands follow the main README but were not exercised end-to-end on the verified car.

Restore the previous plugin state after a partial or unsuccessful activation:

```bat
ssh %SSHOPT% %NBT% "cd /var/opt/hmi/data/rw && for f in NbtCarPlay.manifest NbtCarPlay.xml NbtCarPlay_ALL_Images.zip NbtCarPlay_ALL_Texts.zip libNbtCarPlay.so; do if [ -e NbtCarPlay_prev/$f ]; then mv -f NbtCarPlay_prev/$f Plugins/NbtCarPlay/$f; else rm -f Plugins/NbtCarPlay/$f; fi; done; ls -l Plugins/NbtCarPlay"
```

Restore the previous daemon and decoder:

```bat
ssh %SSHOPT% %NBT% "mount -uw /fs/sda0; slay cpd; sleep 1; cd /fs/sda0/carplay && if [ -e cpd.prev ]; then cp -p cpd.prev cpd; else rm -f cpd; fi; if [ -e nbt_decoder.old ]; then mv -f nbt_decoder.old nbt_decoder; else rm -f nbt_decoder; fi"
```

After a plugin rollback, restart the HMI or use the full sleep cycle described above. Do not stop `nbt_decoder` manually.

## Observed failures and corresponding fallbacks

| Observed failure | Fallback |
|---|---|
| `paramiko.ssh_exception.IncompatiblePeer: Incompatible ssh peer (no acceptable host key)` | Use the documented legacy SSH options or a client configured for this NBT |
| `size mismatch ... remote -1` and `wc` is unavailable | Check the uploaded size with `ls -l` before activation |
| `ldd:FATAL: Could not load library libbz2.so.1` from `tar` | Extract the plugin archive on Windows and upload five files |
| `sync: cannot execute - No such file or directory` | Verify the installed files; do not classify a completed upload as a new failure only because `sync` is absent |
| `libsocket.so.3` from `OnOffDSICommander appreset` | Do not repeat it; use a full sleep cycle on a first installation |

In a follow-up report, include the exact error, last successful step and relevant file sizes. Remove root passwords, VINs, phone names, Bluetooth addresses and other personal data. Do not attach replacement binaries unless the maintainer asks for them.
