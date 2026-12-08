# ublue-nvidia-sync

Use Universal Blue's prebuilt, signed NVIDIA driver on stock Fedora Workstation with Secure Boot.

**Why:** this gets a Fedora + NVIDIA system ready for games that use Easy Anti-Cheat for Linux (EAC v2), such as Fortnite. EAC v2 requires Secure Boot and only trusts kernel modules signed by keys it recognizes. Fedora's kernel key and Universal Blue's key are on that list. The NVIDIA driver from RPM Fusion is not, because `akmod-nvidia` builds it on your machine and signs it with a key generated on that machine.

[Universal Blue](https://universal-blue.org/) (Bazzite, Bluefin, Aurora) builds the NVIDIA open kernel modules in CI and signs them with its own published key. This script installs those modules on regular Fedora, alongside Fedora's own signed kernel, and keeps the two in step.

> **Status:** early. The signature checks and the dnf transaction were tested against the real Universal Blue image on Fedora 45. The full `update` and `restore` runs have not been tested end to end yet. Read the script before running it as root.

## Requirements

- Fedora Workstation (not Atomic/Silverblue; use Bazzite or Bluefin there), x86_64
- Secure Boot enabled
- An NVIDIA GPU supported by the open kernel modules (GTX 16xx, RTX 20xx and newer)
- `sudo dnf install skopeo`

## Install

```bash
git clone https://github.com/pkkid/ublue-nvidia-sync.git
sudo install -m 755 ublue-nvidia-sync/ublue-nvidia-sync /usr/local/sbin/
sudo ublue-nvidia-sync update
```

The first run downloads Universal Blue's signing certificate, checks it against a pinned SHA-256, and asks `mokutil` to enroll it. You pick a one-time password. Reboot, choose **Enroll MOK** in the blue MOK Manager, enter the password, then run `sudo ublue-nvidia-sync update` again to install the driver.

## Usage

```
ublue-nvidia-sync status     show what is installed and what Universal Blue has built (no root)
ublue-nvidia-sync update     enroll the key (first run), then install or update kernel + driver
ublue-nvidia-sync restore    switch back to RPM Fusion's akmod-nvidia driver
```

There is no timer. Nothing updates until you run `update`, and dnf always asks before changing anything. Running it right after your normal `sudo dnf update` works well.

Reboot after an update that installs a new driver. Until then the loaded kernel module and the installed libraries differ, and new GPU apps may fail to start.

## How it works

1. Asks the registry for the digest of `ghcr.io/ublue-os/akmods-nvidia-open:main-<fedora>` with `skopeo inspect`. If it matches the last install, it stops there, so checking costs a tiny request.
2. Otherwise downloads that exact digest (about 800 MB) to a temporary folder under `/var/tmp`, unpacks it, and deletes it when done. Nothing is cached.
3. Checks before installing:
   - every NVIDIA userspace RPM is signed by negativo17's key (pinned by fingerprint), using a keyring that holds only that key
   - every kernel module is signed by `ublue kernel` and built for the target kernel
   - all packages carry the same driver version
4. Installs in one dnf transaction:
   - the matching Fedora kernel, **from Fedora's own repos** with Fedora's signature check. The image also contains kernel RPMs, but they are unsigned rebuilds, so they are never used.
   - Universal Blue's `kmod-nvidia` and negativo17's driver packages
   - `nvidia-driver-selinux` from negativo17's repo (pinned key, limited to that one package)
   - `egl-wayland` and `libva-nvidia-driver` from Fedora
   - removal of RPM Fusion's `akmod-nvidia`, `kmod-nvidia-*` and `xorg-x11-drv-nvidia*`
5. Rebuilds the initramfs, makes the new kernel the default boot entry, and records the digest.

## What it changes on your system

| Path | Purpose |
| --- | --- |
| MOK list | Universal Blue's signing certificate, so Secure Boot loads their modules |
| `/etc/pki/ublue-nvidia-sync/` | the Universal Blue certificate and negativo17's public key |
| `/etc/dnf/repos.override.d/80-ublue-nvidia-sync.repo` | holds kernel packages back in Fedora's repos and NVIDIA packages in RPM Fusion's repos |
| `/var/lib/ublue-nvidia-sync/digest` | digest of the last installed image |

**Kernel updates no longer come from `dnf update`.** A kernel only arrives through `ublue-nvidia-sync update`, together with a driver built for it. Universal Blue builds nightly, so this usually lags Fedora by about a day, more if their builds fail. If a needed kernel has already left Fedora's repos, the update stops and you try again after Universal Blue's next build.

Older kernels stay installed but lose the NVIDIA driver (the driver package is replaced, not added per kernel). Since dnf no longer installs kernels on its own, remove old ones yourself now and then: `sudo dnf remove --oldinstallonly --limit=3`.

## Things to know

- **Suspend and resume.** RPM Fusion's driver ships `nvidia-suspend`, `nvidia-resume` and `nvidia-hibernate` services. negativo17's packages, which Universal Blue uses, do not; they rely on module options in `/usr/lib/modprobe.d/nvidia.conf` instead. Test sleep and resume once after switching.
- **Kernel arguments.** Both drivers blacklist nouveau with kernel arguments and remove them when uninstalled. The script re-applies the right ones after switching either way. Other arguments, such as the ones EAC needs, are not touched.
- **Fedora release upgrades** (for example 45 to 46). Kernels are held back and the driver packages came from local files, so `dnf system-upgrade` may not handle them cleanly. Run `restore` first, upgrade, then run `update` again.
- **Old kernels** lose the NVIDIA driver when a new one is installed, so they are only useful as a text-mode fallback.

## Restore

```bash
sudo ublue-nvidia-sync restore
```

Installs RPM Fusion's `akmod-nvidia`, removes Universal Blue's and negativo17's packages, builds the driver for the default kernel, and removes the dnf override so kernel updates come from Fedora again. If this machine's akmods key is not enrolled, it queues it with `mokutil`. `nvidia-settings`, `nvidia-modprobe` and `nvidia-persistenced` keep their current build until RPM Fusion ships a newer one. Universal Blue's key stays enrolled; remove it with `sudo mokutil --delete /etc/pki/ublue-nvidia-sync/ublue-akmods.der`.

## Notes for Easy Anti-Cheat

This script only handles the driver. EAC v2 also checks your boot setup (for example `lockdown=integrity`, IOMMU, kexec disabled) and reportedly refuses to run while unknown keys are enrolled in MOK. Check Epic's own guidance for the current requirements.

`status` and `update` list any enrolled MOK other than Fedora's and Universal Blue's, with steps to remove it. The script never removes keys itself: anything signed by a removed key stops loading (VirtualBox, v4l2loopback and other DKMS/akmods modules). If one of them is RPM Fusion's akmods key, remove it only after `update` has switched you to Universal Blue's driver.

## Credits

The approach comes from the [Fortnite on Linux guide by deandark](https://deandark.me/FortniteOnLinux/), which builds on an original script by AmilieFOSS. This is an independent rewrite. The drivers are built by [Universal Blue](https://github.com/ublue-os/akmods) and packaged by [negativo17](https://negativo17.org/). This project is not affiliated with Fedora, Universal Blue, negativo17, NVIDIA or Epic Games.

## License

[MIT](LICENSE)
