# BuildRoot

Requirements:

Raspberry pi zero w
A PC (with ubuntu 18.04 or higher)
microSD card
microSD card reader

## Prepare BUILDROOT

```bash 
wget https://www.buildroot.org/downloads/buildroot-2019.08.tar.gz
tar xvjf buildroot-2019.08.tar.gz
cd buildroot-2019.08

### Buildroot initial configuration:

make help
make list-defconfigs
make 

#  raspberrypi0_defconfig              - Build for raspberrypi0
#  raspberrypi0w_defconfig             - Build for raspberrypi0w
#  raspberrypi2_defconfig              - Build for raspberrypi2
#  raspberrypi3_64_defconfig           - Build for raspberrypi3_64
#  raspberrypi3_defconfig              - Build for raspberrypi3
#  raspberrypi3_qt5we_defconfig        - Build for raspberrypi3_qt5we
#  raspberrypi4_defconfig              - Build for raspberrypi4

make raspberrypi0w_defconfig

# Compiling times may vary "3 hours in my case"

make all

# If no errors then continue editing the image to add wifi, bash, ssh,

make menuconfig

# Read through each section. 

# Target options –> leave it default
# Build options –> select enable compiler cache
# Toolchain –> Enable wchar support
# System config -> change system hostname, system banner, root password , enable install timezone info
# Hardware Handling
# Hardware Handling -> Firmware -> rpi-wifi-firmware

#  Network applications

# Networking applications -> wpa_supplicant
# Networking applications -> wpa_supplicant - Enable 80211 support
# Networking applications -> dropbear
# Networking applications -> openssh

#  Target Packages -> Shell and utilities

# Target Packages -> Shell and utilities ->bash
# Also under System configuration -> under root password change shell to bash, also run Getty login prompt after boot.

make all
```
IF no error in output , look in buildroot/output/images/ for sdcardimage.img 


# Enabling Wi-Fi

```bash
# enable the Wi-Fi interface of the Raspberry Pi Zero W, so it will be able to connect to any Wi-Fi network.

# wpa_supplicant
# Create a file, named interfaces in buildroot/board/raspberrypi/ The auto wlan0 will insures that wlan0 is started when ifup -a is run, which is done by the init scripts.


auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
    pre-up /etc/network/nfs_check
    wait-delay 15

auto wlan0
iface wlan0 inet dhcp
    pre-up wpa_supplicant -D nl80211 -i wlan0 -c /etc/wpa_supplicant.conf -B
    post-down killall -q wpa_supplicant
    wait-delay 15

iface default inet dhcp
```
#wpa_supplicant.conf

```bash
# Create another file, named wpa_supplicant.conf with wpa_passphrase in buildroot/board/raspberrypi/ (all the other raspberrypi* are symlinks to this folder). It should look like something like this:

ctrl_interface=/var/run/wpa_supplicant
ap_scan=1

network={
   ssid="EDIT_THIS"
   psk="EDIT_THIS"
}

```


``` post-build.sh ```

The hotplug helper must be set as mdev and write /etc/mdev.conf file. 

The mdev package itself has some helper script for this and can be used directly. 

The config files must be copied to the following buildroot/board/raspberrypi/post-build.sh:
```
cp package/busybox/S10mdev ${TARGET_DIR}/etc/init.d/S10mdev
chmod 755 ${TARGET_DIR}/etc/init.d/S10mdev
cp package/busybox/mdev.conf ${TARGET_DIR}/etc/mdev.conf

cp board/raspberrypi/interfaces ${TARGET_DIR}/etc/network/interfaces
cp board/raspberrypi/wpa_supplicant.conf ${TARGET_DIR}/etc/wpa_supplicant.conf
cp board/raspberrypi/sshd_config ${TARGET_DIR}/etc/ssh/sshd_config
```
Now the sshd config file

open/mount your sdimage.img file previously generated and copy /etc/ssh/sshd_config to buildroot/board/raspberrypi/ and add
```
PermitRootLogin yes
PermitEmptyPassword yes
```
then we compile the sdcard

```
make all

```
If no errors 

you should have a fully working raspberry pi zero w Linux custom image with ssh and wifi also you can add anything to this base build like wiringpi, gpio library, python, etc even qt and Xorg, keyboard support, mouse, etc can be added.

# CREDITS:

- https://ltekieli.com/buildroot-with-raspberry-pi-what-where-and-how/

- https://unix.stackexchange.com/questions/205271/sshd-not-starting-after-boot-on-embedded-linux-built-with-buildroot

- https://blog.crysys.hu/2018/06/enabling-wifi-and-converting-the-raspberry-pi-into-a-wifi-ap/

- https://unix.stackexchange.com/questions/396151/buildroot-zero-w-wireless

- https://www.linkedin.com/in/amrith-h-namboodiri/
