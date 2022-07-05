* On the customization of shell prompt, in case the machine shows two IP addresses, it can affect negatively the graphics of the prompt. For solving it, the secondary IP address can be removed in the following manner `ip -4 addr | grep -v '127.0.0.1' | grep -v 'secondary' | grep -oP '(?<=inet\s)\d+(\.\d+){3}'`.
* In case a script must be run by NetworkManager service at the login of the user, NetworkManager runs as root or nobody, and, on the script, environment variables as `$HOME` or `$USER` cannot be recognized because unknown.
* On WMware, if the screen autosize is not working after a reboot, verify if `vmtoolsd.service` is running and add the following modules `MODULES=(vsock vmw_vsock_vmci_transport vmw_balloon vmw_vmci vmwgfx)` to `/etc/mkinitcpio.conf` and then execute `sudo mkinitcpio -P` and then reboot.
* If the user would like to use Alacritty as terminal, amd the mouse pointer disappears across the terminal itself, it means that in `/usr/share/icons/default/index.theme` is set a non-existing cursor theme. For fixing it, change the cursor theme with the current existing cursor theme, for example:
```
[Icon Theme]
Inherits=Breeze_Hacked
```
* On Alacritty, the user can run Neofetch only at the startup of the terminal without executing it if you further call BASH or FISH. For doing it, add the following code in `alacritty.yaml`:
```
shell:
  program: /usr/bin/fish
  args:
    - --login
    - --init-command
    - neofetch
```
* After the installation of a new Athena version, if the screen freezes after login and need to resize the Virtual Machine window for seeing the update of the desktop, the issue could be in `/usr/lib/calamares/modules/displaymanager/main.py` that go to write `XSession=gnome-xorg` string inside `/var/lib/AccountsService/users/*username*`. This causes freezing because Athena uses Wayland instead of xorg. For solving it, need to change the `main.py` or `dm_main.py` file, scroll to the Desktop Environment section and change the variable from `gnome-xorg` to `gnome`. Usually, the new versions of Calamares have already this change, so the user can suffer this issue if it takes Calamares from a non-official source.

* During the ISO creation process, the users in `/etc/passwd` must be set with BASH shell and not FISH shell otherwise, when the user logs in, all the scripts in `/etc/profile.d` directory cannot be sourced or parsed because they are written in BASH language. BASH language differs from FISH language. In Athena the change of shells is performed only at the end in the `run-once.sh` script.

* After the installation of a GNOME Extension, if the user would like to avoid to reboot the system, it can execute: `busctl --user call org.gnome.Shell /org/gnome/Shell org.gnome.Shell Eval s 'Meta.restart("Restarting…")'`.

* If the user is experiencing a logout freezing, inside the Athena Repository, in the module `athena-calamares-config/etc/calamares/modules/displaymanager.conf`, set GDM as Display Manager if you the user is using it and `gnome-wayland` as `XSession`. Avoid to use `gnome-xorg` otherwise the user will suffer freezing at login when autologin is set.

* For installing Firefox extension by CLI avoiding to interact with the "Install" popup message of the browser, the user can export `$HOME/.mozilla/firefox` containing all the preferred extensions from the source machine and import it to the target machine. Do this operation in a fresh environment for avoiding to store user data in the browser.

* If the Calamares modules don't change according the changes applied in the `.conf` files, pay attention to the first lines because some of them are pointing to a source not containing the last changes. Just comment the line with this source.

* If `.gresource`file in `/usr/share/gnome-shell` can produce issues after a GNOME update, just recompile it inside an environment with the new version of GNOME.

* For setting a new mouse pointer theme (i.e., `Breeze_Hacked`), download and compile it. After the compilation, the resulting files are moved to `$HOME/.icons/Breeze_Hacked` and, for storing it at the creation of ISO, copy it to `airootfs/etc/skel/.icons`. For setting it, dconf is needed to set this theme as explained in the related Wiki section. For setting it during the usual system usage, open "Gnome Tweaks" -> "Appareance"

* After a package installation the user gets some "corrupted" error message, run `sudo pacman -Syyu`.

* If the user chooses a different Display Manager for Live Environment instead of GDM, remember to apply this change inside Athena Repository in `athena-system-installation/usr/local/bin/athena-displaymanager-check` and set the chosen Display Manager as first IF condition above the other ones, otherwise the user choice will be overwritten. Remember also to link the right Display Manager service in `/usr/lib/systemd/system` to `airootfs/etc/systemd/system`.

* When Calamares Installer is run, if it cannot find a module, verify its presence in `/usr/lib/calamares/modules`. If it is there, the issue is the absence of a package that is not installed but it was built together Calamares in the source environment. In this case, once the package has been detected, if it is not needed, rebuild Calamares excluding this package by `cmake` arguments.

* During the `makepkg -si` process for installing a local package in the current system, if the user gets:
```
==> Starting pkgver()...
fatal: not a git repository (or any parent up to mount point /)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).
fatal: not a git repository (or any parent up to mount point /)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).
==> ERROR: A failure occurred in pkgver().
    Aborting...
```
the issue could be related to the absence of the `.git` directory with its files that are needed for identifying the git version of the package, so execute a `git clone <repository-URL>`.

* If on `discordo` application some fonts are weird, install `gnu-free-fonts package` package.

* If the user is getting these errors when is building a PKGBUILD: `ERROR: ld.so: object 'libfakeroot.so' from LD_PRELOAD cannot be preloaded (cannot open shared object file): ignored.` and `touch: setting times of './etc': Operation not permitted` could mean u are using sudo command inside the PKGBUILD. Remove it altrimenti l'owner cambia a "root".

* If a startup script is not run, check in `profiledef.sh` the presence of `["/<script-path>/<script-name>"]="0:0:744"` or `["/<script-path>/<script-name>"]="0:0:755"` based on the needed permissions.

* In case on GitHub there is an icon of a folder with an arrow, and it is not possible to pull it, follow: https://stackoverflow.com/questions/62056294/github-folders-have-a-white-arrow-on-them

* For preventing to get an error related to an old key of Athena Repository during the creation of the ISO, as:
```
Package (2)                            Old Version  New Version  Net Change  Download Size

blackarch/blackarch-keyring            20140118-3   20180925-5    -0.02 MiB       0.02 MiB
athena-repository/mkinitcpio-openswap  0.1.0-1      0.1.0-3        0.00 MiB       0.01 MiB

Total Download Size:    0.03 MiB
Total Installed Size:   0.02 MiB
Net Upgrade Size:      -0.02 MiB

:: Proceed with installation? [Y/n] 
:: Retrieving packages...
 blackarch-keyring-20180925-5-any downloading...
 mkinitcpio-openswap-0.1.0-3-any downloading...
checking keyring...
downloading required keys...
:: Import PGP key E0CF5924036306BF, "Antonio Voza <vozaanthony@gmail.com>"? [Y/n] error: key "E0CF5924036306BF" could not be looked up remotely

error: required key missing from keyring
error: failed to commit transaction (unexpected error)
Errors occurred, no packages were upgraded.
```
it means that the packages of the repository are still signed with the old key, so the current `.zst` and `.zst.sig` files must be deleted and the packages must be built again and signed with the new key and pushed to the repository. This task must be done for all the packages inside the repository.

* After the building of a package, remember to delete `src` and `pkg` folder because they could contain some broken symbolic links that could block the deployment of the package on GitHub page repository.

* For editing some messages in the GRUB at boot time, refer to `archiso/syslinux` and `archiso/efiboot`

* If you get the error:
```
==> Signing package(s)...
==> WARNING: Failed to sign package file hyper-athena-config-1.0.0-1-x86_64.pkg.tar.zst.
```
remember that the repository key must be both on pacman-key list keys but also on gpg list keys, so we need to:
```
sudo pacman-key --recv-keys A3F78B994C2171D5 --keyserver keyserver.ubuntu.com
gpg --recv-keys 5A34EB551197A065F8A401AFA3F78B994C2171D5 keyserver.ubuntu.com
```
Note: The signature checking implemented in makepkg does not use pacman's keyring, instead relying on the user's keyring. It means that is is related to keys in `$HOME/.gnupg`. When the user signs a package and gets `==> ERROR: The key A3F78B994C2171D5 does not exist in your keyring.`, it means the user didn't import correctly the private key. The private key must be imported with no `sudo` by `gpg` command, otherwise it will be imported with errors.
NOTE: `gpg import/recv-keys/list-keys` commands are different by `pacman-key import/recv-keys/list-keys` commands.