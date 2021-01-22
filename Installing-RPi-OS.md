Many flavors of Linux exist, and even more different devices can have Linux installed on them. This guide focuses on installing Linux on Raspberry Pi devices. Installation on a virtual machine (VM) is also considered, as it can be useful to install XWare on a VM for testing purposes.

## Raspberry Pi OS

Raspberry Pi OS (previously Raspbian) is a debian-based Linux installation made specifically for Raspberry Pi devices. Using a Raspberry Pi or any other low cost computer currently requires a monitor and a mouse to operate XWare.

1. Download the ‘Raspberry Pi OS (32-bit) with desktop’ image from https://www.raspberrypi.org/downloads/raspberry-pi-os/

<p align="center"> <img src="img/rpi-os-image.png" width="50%" heigth="50%"> </p>

2. Extract the downloaded ZIP, and use _Balena Etcher_ or other burner software to write the resulting image to a Micro SD card: https://www.balena.io/etcher/
3. Insert the SD card in a Raspberry Pi, connect a monitor and turn it on.
4. Boot up the Raspberry Pi or the Virtual Machine and follow the screen prompts to finalize the installation of Raspberry OS. Note that a real Raspberry will require an HDMI monitor and keyboard/mouse for the initial setup.

<p align="center"> <img src="img/rpi-os-welcome.png" width="50%" heigth="50%"> </p>

5. Make sure to properly setup an Ethernet or WiFi internet connection, as this will be required for data transmission and for installing the necessary packages.

## Virtual Machine

1. Download the ‘Debian Buster with Raspberry Pi Desktop’ image from https://www.raspberrypi.org/downloads/raspberry-pi-desktop/

<p align="center"> <img src="img/rpi-desktop-image.png" width="50%" heigth="50%"> </p>

2. Download and install a virtual machine software. This guide will use VMWare Tools which is free for personal non-commercial use: https://www.vmware.com/products/workstation-player.html
(UNDER CONSTRUCTION)
