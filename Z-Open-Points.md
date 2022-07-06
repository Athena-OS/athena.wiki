- Manage `run-once.sh` for cases where network connection is down: https://wiki.archlinux.org/title/NetworkManager#Network_services_with_NetworkManager_dispatcher and understand if add a command that deletes `run-once.sh` file itself. Verify if the `export SHELL=...` line works always even if I run it one time or if I need to keep it.

- Evaluate the installation of `notion-app-enhanced`.

- Implement `intel-ucode` and `amd-ucode` in the mkinitcpio HOOKS during the installation phase, because currently in the target systems seems to be absent.

- Implemente custom grub.

- Implement **Chaotic** repository in order to have `mkinitcpio-openswap` and remove it from `athena-repository`.

- In `athena-system-installation` local packge, `athena-fixes` is useless because each time it sees a display manager different from SDDM, deletes the current one and enforces SDDM. I don't call `athena-fixes` anywhere, so maybe I can delete it directly.

- `/usr/local/bin/athena-graphical-target` has never effect because, based on the GPU, substitutes `settings-advanced.conf` of Calamares, but I never use it. Evaluate if working on it in the future.

- Change Arcolinux icon in `/etc/skel/.config/autostart/athena-welcome-app`.

- Change all the Arch Linux images (`/usr/share/athena-welcome-app/images`) called by `.py` files. Change also Arcolinux descriptions in `GUI.py`. Change also some Arcolinux icons and images references in `PKGBUILD` and `/etc/xdg/autostart/athena-welcome-app`.

- Change Arcolinux PNG reference in `/etc/pacman.d/hooks/athena-system-config-logo.hook`. Same for `filesystem-logo.hook`. Change Arcolinux references in `/usr/lib/os-release-athena`. They are all in the `athena-system-config` package.

- Edit Arcolinux icons and images in  `/usr/share/icons` and `/usr/share/pixamps`. They are in the `athena-system-config` package.

- Change references to GitHub links of Arcolinux in `/usr/local/bin/athena-fix-sddm-config` in the `athena-system-config` package.

- Change one file reference of Arcolinux Github in `/usr/local/bin/get-nemesis-on-athena` in the `athena-system-config` package.

- Change Arcolinux link references in `/usr/local/share/athena/release/os-release-athena` in the `athena-system-config` package.