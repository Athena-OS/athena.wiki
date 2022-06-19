## Modes

Athena OS is based on Arch Linux. At the beginning of the project, we started from an Arch Linux ISO and built Athena step by step, tailoring it with functional and non-functional requirements.

The steps involved for the creation of the base of Athena are shown. During the development phase, Athena has been built in two different ways:
* Direct: Arch Linux was used as base and built manually with only modules we need
* ISO: Arch Linux was used as base and built automatically with only modules we need. The automation has been reached by using [Archiso](https://wiki.archlinux.org/title/archiso#:~:text=Archiso%20is%20a%20highly%2Dcustomizable,linux%20installers%20or%20other%20systems.)

## Direct Approach
Create a Virtual Machine with at least 80 GB of disk space.

### Enable EFI
In case we are using VirtualBox, enable EFI by the Virtual Machine settings we create:
* Click on your Virtual Machine label of VirtualBox
* Click on Settings -> System -> Motherboard -> Enable EFI
Don't enable 3D Acceleration on VirtualBox because bugged.

In case we are using VMware, create a new Virtual Machine by selecting `I will install the operating system later`.

Go to the VMware Virtual Machine folder we just created, edit the `.vmx` file by a text editor and add the following line on the 2nd row:
```
firmware = "efi"
```
Run the Virtual Machine and the screen will stop on some messages related EFI loading. Go above on Player menu -> Removable Devices -> CD/DVD (IDE) -> Settings -> Select the Arch Linux `.iso`. Then again, Player menu -> Removable Devices -> CD/DVD (IDE) -> Connect and wait some minutes and we should get the access to the EFI Boot Manager. Choose the 2nd voice `EFI VMWare Virtual IDE CDROM Drive (IDE 1:0)` and we get the Arch Boot Window for UEFI.
Furthermore, we can enable `Accelerate 3D graphics` by the Virtual Machine settings.

### Setting up the disk (with UEFI)
Get the list of disks and their size:
```
$ fdisk -l
```
Let's guess we get `/dev/sda`.

For setting the disk:
```
fdisk /dev/sda

Command (m for help): p

Command (m for help): g

Command (m for help): n
Partition number (1-128, default 1):
First sector (2048-xxxxxx, default 2048):
Last sector, +/- sectors or +/-size{K,M,G,T,P} (2048-xxxxx, default xxxxx): +500M

Command (m for help): t
Selected partition 1
Partition type or alias (type L to list all): 1
Changed type of partition 'Linux filesystem' to 'EFI System'.

Command (m for help): p

Command (m for help): n
Partition number (2-128, default 2):
First sector (xxx-xxxxxx, default xxx):
Last sector, +/- sectors or +/-size{K,M,G,T,P} (xxx-xxxxx, default xxxxx):

Command (m for help): t
Partition number (1-2, default 2):
Partition type or alias (type L to list all): 43
Changed type of partition 'Linux filesystem' to Linux LVM'.

Command (m for help): p
[Now we see two partitions: EFI System (/dev/sda1) and Linux LVM (/dev/sda2)]

Command (m for help): w
```
Now we wrote the changes. Here we will create two logical volumes: `lv_root` and `lv_home` but if you allocated not much space and want to avoid any disk space issues, create only one logical volume.
```
$ mkfs.fat -F32 /dev/sda1

$ pvcreate --dataalignment 1m /dev/sda2

$ vgcreate volgroup0 /dev/sda2

$ lvcreate -L 50GB volgroup0 -n lv_root

$ lvcreate -l 100%FREE volgroup0 -n lv_home

$ modprobe dm_mod

$ vgscan

$ vgchange -ay

$ mkfs.ext4 /dev/volgroup0/lv_root

$ mount /dev/volgroup0/lv_root /mnt

$ mkfs.ext4 /dev/volgroup0/lv_home

$ mkdir /mnt/home

$ mount /dev/volgroup0/lv_home /mnt/home

$ mkdir /mnt/etc

$ genfstab -U -p /mnt >> /mnt/etc/fstab

$ cat /mnt/etc/fstab #Check if there are no errors
```

### Install Arch Linux
We just set the partition. Now we must install Arch Linux that will be our base for Athena:
```
$ pacstrap -i /mnt base

$ arch-chroot /mnt

$ pacman -S linux linux-headers
```
OR
```
$ pacman -S linux-lts linux-lts-headers
```
OR install all of them. Let's guess to install linux and linux-headers:
```
$ pacman -S nano

$ pacman -S base-devel openssh
```
OpenSSH is optional. If you install it, be sure to run `systemctl enable sshd` after the installation.
```
$ pacman -S networkmanager wpa_supplicant wireless_tools netctl inetutils

$ pacman -S dialog

$ systemctl enable NetworkManager

$ pacman -S lvm2

$ nano /etc/mkinitcpio.conf
```
Scroll until the first uncommented `HOOKS=(base udev autodetect modconf block filesystems keyboard fsck)` and add `lvm2` as:
`HOOKS=(base udev autodetect modconf block lvm2 filesystems keyboard fsck)`.
```
$ mkinitcpio -p linux
```
If you installed `linux-lts` instead of `linux`, run `mkinitcpio -p linux-lts`.
```
$ nano /etc/locale.gen
```
Uncomment `en_US.UTF-8 UTF-8`.
```
$ nano /etc/locale.conf
```
Add `LANG=en_US.UTF-8`.
```
$ locale-gen

$ passwd
Enter root password

$ useradd -m -g users -G wheel <your-username>

$ passwd <your-username>
Enter <your-username> password

$ pacman -S sudo

$ EDITOR=nano visudo
```
Scroll down and uncomment `# %wheel ALL=(ALL) ALL` and save the file.

### Install GRUB
Let's install GRUB as bootloader of our OS:
```
$ pacman -S grub dosfstools os-prober mtools

$ pacman -S efibootmgr #If you are using UEFI partition

$ mkdir /boot/EFI

$ mount /dev/sda1 /boot/EFI

$ grub-install --target=x86_64-efi --bootloader-id=grub_uefi --recheck # It works in case of UEFI partition

$ ls -l /boot/grub
Check if "locale" folder exists. If does not, mkdir /boot/grub/locale

$ cp /usr/share/locale/en\@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo #en is related to language

$ pacman -S intel-ucode # if you have AMD, install amd-ucode

$ grub-mkconfig -o /boot/grub/grub.cfg

$ exit

$ umount -a

$ reboot
```
If you are on VirtualBox, save a snapshot of the Virtual Machine. If you are on VMware Workstation Player, make a backup of the folder containing your Virtual Machine files.

### Post-Install Tweaks
We proceed to install the Swap partition and some drivers (e.g., NVIDIA)
```
$ su
Enter root password

$ cd /root

$ dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress

$ chmod 600 /swapfile

$ mkswap /swapfile

$ cp /etc/fstab /etc/fstab.bak

$ echo '/swapfile none swap sw 0 0' | tee -a /etc/fstab

$ cat /etc/fstab
# Check if the line is inserted correctly

$ free -m

$ mount -a

$ free -m

$ swapon -a

$ free -m

$ timedatectl set-timezone Europe/Zurich

$ systemctl enable systemd-timesyncd

$ hostnamectl set-hostname <your-hostname>

$ nano /etc/hosts
# Add:
127.0.0.1 localhost
127.0.1.1 <your-hostname>

$ pacman -S xorg-server # I don't install it

$ pacman -S nvidia # if we installed linux-lts package at the beginning, install nvidia-lts. If you don't have NVIDIA, install mesa package

$ pacman -S wget which git man-db man-pages

$ mandb # command to generate the search database for manpage entries.

# Check if unset MANPATH so that mandb could use the man_db.conf (check also the content of man_db.conf for checking what it contains)
```
Note that generally NVIDIA drivers don't work in VirtualBox and VMware Workstation Player environment. You cannot install drivers for the Host's Graphics Adapter in a Virtual Machine because GPU passthrough is not available on VM softwares. So you are always using a virtual graphics adapter and not the one installed on your host OS. The Virtual Machine does not see your GPU and uses its own Drivers when VMware Tools or VirtualBox Guest Additions are installed.

Now, let's install Virtual Machine tools. If we are working on WMware, install:
```
$ pacman -S open-vm-tools

$ systemctl enable vmtoolsd.service

$ systemctl enable vmware-vmblock-fuse.service
```
If we are working on VirtualBox:
```
$ pacman -S virtualbox-guest-utils xf86-video-vmware # You need both of them if you are using VirtualBox

$ systemctl enable vboxservice
```

### Install GNOME
Athena is based on GNOME as Desktop Environment because of the usage of particular GNOME extensions. The GNOME package will install also GDM display manager. As display protocol, we will use Wayland:
```
$ pacman -S gnome

$ pacman -S gnome-tweaks wayland

$ systemctl enable gdm # Enabling this, it allows the login window to appear at startup. GDM is the display manager of GNOME

$ reboot
```
For native installation of Athena where you can use NVIDIA drivers, you can follow these links for better integrating NVIDIA with Wayland:
* https://www.youtube.com/watch?v=_YtgszmnfN8
* https://www.youtube.com/watch?v=qmvWQlsFc38&ab_channel=babyWOGUE

Source: https://www.youtube.com/watch?v=DPLnBPM4DhI&ab_channel=LearnLinuxTV