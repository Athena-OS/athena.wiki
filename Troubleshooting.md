* On the customization of shell prompt, in case the machine shows two IP addresses, it can affect negatively the graphics of the prompt. For solving it, the secondary IP address can be removed in the following manner `ip -4 addr | grep -v '127.0.0.1' | grep -v 'secondary' | grep -oP '(?<=inet\s)\d+(\.\d+){3}'`
* In case a script must be run by NetworkManager service at the login of the user, NetworkManager runs as root or nobody, and, on the script, environment variables as `$HOME` or `$USER` cannot be recognized because unknown
* On WMware, if the screen autosize is not working after a reboot, verify if `vmtoolsd.service` is running and add the following modules `MODULES=(vsock vmw_vsock_vmci_transport vmw_balloon vmw_vmci vmwgfx)` to `/etc/mkinitcpio.conf` and then execute `sudo mkinitcpio -P` and then reboot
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

* After the installation of a GNOME Extension, if the user would like to avoid to reboot the system, it can execute: `busctl --user call org.gnome.Shell /org/gnome/Shell org.gnome.Shell Eval s 'Meta.restart("Restarting…")'`

* If the user is experiencing a logout freezing, inside the Athena Repository, in the module `athena-calamares-config/etc/calamares/modules/displaymanager.conf`, set GDM as Display Manager if you the user is using it and `gnome-wayland` as `XSession`. Avoid to use `gnome-xorg` otherwise the user will suffer freezing at login when autologin is set.

* For installing Firefox extension by CLI avoiding to interact with the "Install" popup message of the browser, the user can export `$HOME/.mozilla/firefox` containing all the preferred extensions from the source machine and import it to the target machine. Do this operation in a fresh environment for avoiding to store user data in the browser.