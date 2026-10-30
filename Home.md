# Colibry — project documentation

## 1. What Colibry is

Colibry is a Linux distribution for people who do not want to think about
computers. The design premise: a gamer launching a game and a
grandmother opening a photograph of her grandson use the system in
exactly the same way, because the system never asks either of them to be
an administrator. Three rules stand above the whole architecture:

1. **Security is on, always, by default.** No "enable the antivirus", no
   "update the database", no "careful, this file came from the internet".
   A USB stick with malware on it cannot break anything — not because
   the user was careful, but because it architecturally cannot.
2. **The system maintains itself.** Memory, indexing, updates, cleanup —
   everything happens quietly, in the background, during idle moments.
   When everything went well, the user never learns anything happened.
3. **Everything is the same everywhere.** Laptop, desktop, tablet,
   phone: one system, one applications set, one account, one set of
   files. The device determines how the interface is laid out on the
   screen, never what the system can do.

## 2. The boot chain, end to end

This is the most load-bearing property of Colibry: **no text renders on
the display between the firmware and the desktop.** The chain:

1. **Firmware** hands over to a custom EFI image (`iso/efi-image.nix`).
   Its GRUB configuration sets `timeout=0`, and its only boot entry
   boots the kernel immediately with `terminal_output console` before
   any GRUB painting — the firmware logo simply freezes.
2. **Kernel** boots with `quiet loglevel=0` and systemd status output
   disabled (`rd.systemd.show_status=false`, `systemd.show_status=false`).
   The console parameters name both ttyS0 (diagnostics) and tty0 (so the
   framebuffer console initializes for the wizard to paint on).
3. **Initrd** loads the DRM driver modules (`virtio_gpu`, `bochs`,
   `vmwgfx` — the virtual GPUs of common hypervisors; native hardware
   drivers take over later) and starts Plymouth.
4. **Plymouth** (`modules/plymouth.nix`, theme sources in
   `assets/plymouth/colibry/`) renders a full-screen black stage with
   the white logo centered on it. The theme registers no progress and no
   message callbacks: progress updates and boot status messages cannot
   change a single pixel. Disk encryption passphrases render as pixel
   dots under the logo — never a character.
5. **The OOBE wizard** (`scripts/colibry-oobe.sh`, unit
   `colibry-oobe.service`) owns tty1 as a kiosk. Its first frame wrapper
   paints the whole screen black and then quits Plymouth — the handover
   shows the wizard's painted buffer at once, with no intermediate text.
6. **Installation** runs behind the same splash: the wizard raises
   Plymouth again, runs the installer, and drops it after. The screen
   shows the logo for the entire installation.
7. **The installed system** boots the same chain: silent EFI image,
   Plymouth logo, LUKS passphrase as dots, login screen.

Every stage of this chain is debuggable from the serial console alone:
`colibry-serial-journal` mirrors the journal, and
`colibry-boot-diagnostics` prints the command line, DRM modules, DRM
nodes, Plymouth journal lines and failed units once per boot.

## 3. The installer

### 3.1 The wizard (`scripts/colibry-oobe.sh`)

A six-step kiosk on tty1 (language, region and time zone, keyboard
layouts, computer name and root password, user accounts, disk). Design
properties:

- **Resumable**: after every finished step the answers are rewritten to
  `/var/lib/colibry-oobe.json` (rename-into-place, never truncated), and
  the state file records finished steps; a reboot or crash lands on the
  first unfinished step.
- **Single password**: the root password chosen in step 4 is also the
  disk encryption passphrase. Its plaintext lives in
  `/run/colibry-oobe.rootpw` (RAM) and in the `COLIBRY_LUKS_PASS`
  environment variable of the installer process; only its sha512-crypt
  hash enters the answers document.
- **Two Plymouth handovers** frame the session (see §2).

The wizard runs as a systemd service (`iso/oobe-session.nix`) that owns
tty1, restarts on unexpected exits, and — through `OnFailure` — drops to
a rescue root shell on tty2 only when the installation has not finished
(`/run/colibry-oobe.done` missing). `plymouth-quit.service` is disabled
in the live session: the wizard is the sole owner of the splash timing.

### 3.2 Disk phase (`scripts/install-to-disk.sh`)

Inputs: the answers JSON, the users handover
(`username<TAB>password` lines) and the passphrase in the environment.

1. **Validation** — the disk must be a block device and unmounted; the
   users handover must be well-formed.
2. **Windows-like layout** — GPT, a 1 GiB EFI system partition, one
   system partition sized by the answers (`auto` = 80 GiB, or 25% of
   disks under 320 GiB; `max` takes everything after the ESP; a custom
   size must be at least 24 GiB). Everything after the root partition
   stays unallocated, like a factory Windows install — the dynamic swap
   service grows into it later.
3. **LUKS2** — AES-XTS-512, Argon2id PBKDF, passphrase from stdin (never
   a command line). The opened mapping is `colibry-root`.
4. **The root-password handover** — `/mnt/etc/colibry/root-password`
   (mode 0600) is planted before the passphrase is unset; a one-shot
   service on the first boot applies it with chpasswd and removes it.
5. **btrfs** — one filesystem with five subvolumes: `@` (system),
   `@home` (homed containers), `@var` (mutable state), `@snapshots`
   (timeline), `@swap` (nodatacow swap area, a 2 GiB swap file activated
   immediately). zstd compression everywhere; noatime.
6. The ESP mounts at `/mnt/boot` — systemd-boot installs its loader
   there.

### 3.3 System phase (`scripts/install-system.sh`)

Sourced by the disk phase, so both share one process, one trace log and
one failure surface.

1. The distribution flake is copied from `/etc/colibry/flake` to
   `/mnt/etc/nixos/colibry` — the installed system is self-contained and
   updatable offline.
2. `nixos-generate-config` captures the mounted layout; the generated
   LUKS stanza is stripped (the mapping only exists in the installer)
   and the boot device is declared in `local.nix` instead.
3. `installed-boot.nix` pins silent systemd-boot (`consoleMode = "max"`,
   editor disabled, timeout 0).
4. `local.nix` carries every wizard answer (hostname, time zone, locale,
   console keymap, XKB layouts, `colibry.updates.enable = false`) and,
   when encryption is on, `boot.initrd.luks.devices."colibry-root"` by
   partition label.
5. The closure is built offline against the live store
   (`--option substitute false`), then `nixos-install` installs it with
   `--no-root-passwd` (the root password arrives via the handover).
6. First-boot handover files: `/mnt/etc/colibry/homed-users` (mode 0600)
   and the `firstboot` marker.

### 3.4 First boot of the installed system

- `colibry-root-password.service` (modules/encryption.nix) applies the
  root password and removes the handover file.
- The provisioning service creates every user from `homed-users` as a
  systemd-homed container (LUKS home on btrfs), forces a password change
  at first login and removes the file.
- The base swap file is activated from the fstab entry generated during
  installation; the dynamic swap service takes over from there.

## 4. The boot screen theme

Sources live in `assets/plymouth/colibry/`: the splash script, the theme
descriptor template (with a `@themeDir@` placeholder) and the logo SVG.
`modules/plymouth.nix` rasterizes the logo at image build time, bakes
the store path into the descriptor and registers the theme.

The script's contract:

- black background covering the framebuffer from the first moment, so no
  earlier console output can bleed through;
- the logo centered at its natural size;
- **no progress callback** — boot progress cannot change a pixel;
- **no message callback** — status messages can never render;
- passphrases render as white dots under the logo; interactive questions
  render their typed characters as white text; nothing else.

The old `plymouth/spark/` directory at the repository root is dead
leftover from the project's previous name and must not exist.

## 5. Diagnostics and the serial console

The display belongs to the user; the serial port belongs to the
engineer. Every Colibry system runs:

- `colibry-serial-journal.service` — streams the live journal to ttyS0
  (last 400 lines first, so early-boot messages are visible too);
- `colibry-boot-diagnostics.service` — one-shot probe per boot: kernel
  command line, DRM modules, DRM nodes, Plymouth/DRM journal lines,
  failed units.

`run.sh` records the full serial output of the test VM into
`colibry.log`, with the exact ISO hash and size in the header, so every
log line is attributable to an exact image.

## 6. Security model (summary)

- Privileged system, unprivileged user, isolated applications.
- The disk is encrypted whole — system, data and swap — in LUKS2; one
  passphrase opens the device and the account.
- Each application runs in its own isolated environment; networked
  programs cannot see files without an explicit user action, office
  programs have no network at all. No permission dialogs — the boundary
  is drawn in advance.
- USB media mount read-only and are scanned; infected media are removed
  automatically; USBGuard blocks keyboard emulators and other BadUSB
  devices.
- All DNS goes through a local resolver with DNSSEC and encrypted
  upstreams; blocklists cut trackers and malicious domains; plaintext
  DNS never leaves the machine.
- AIDE watches system file integrity; auditd records security events;
  MAC randomization is on.

## 7. Working on the project

```sh
./build.sh          # build the installer ISO, print its sha256, clean the store
./build.sh run      # build, then boot it in QEMU (serial log in colibry.log)
./build.sh clean    # drop the result link and garbage-collect
```

Rules that keep the boot chain intact:

- Never register a progress or message callback in the Plymouth theme.
- Never enable `plymouth-quit.service` in the live session.
- Keep kernel and systemd status output disabled in `configuration.nix`.
- Every new installer script goes through the preflight parse check in
  `build.sh` and through `iso/oobe-files.nix` (which installs it to
  `/etc/colibry/` with a build-time `bash -n`).
- A file with no references is deleted, not kept.

## 8. Roadmap

Phases, in dependency order; each ends in a version that can be
installed and touched:

0. **Foundation** — the ISO installs a complete system (this document).
1. **The Colibry shell** — the own graphical shell replaces the interim
   desktop; the interim TUI wizard becomes a graphical installer.
2. **Memory and scheduler** — dynamic swap partition inside LUKS2 with
   online resize, application freezing under pressure, game profile; a
   sched_ext scheduler policy with measured interactivity.
3. **Security completion and Recovery** — Secure Boot, the Recovery
   micro-system on its own boot entry (diagnostics, rollback, offline
   antivirus, bootloader repair).
4. **Updates and Timeline** — snapshot scheme with boot confirmation and
   automatic rollback; the visual history timeline in developer mode.
5. **Device mesh** — one account, one file space across all devices of a
   person, resource borrowing between devices.
6. **Agents** — task orchestration across local and mesh models, no chat
   surface.
7. **Cross-device computation** — workloads flowing to idle devices.
8. **Migration** — one-button import from other systems, copy never move.
9. **All form factors** — phone and tablet adaptations.
