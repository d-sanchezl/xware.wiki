Many flavors of Linux exist, and even more different devices can have Linux installed on them. This guide focuses on installing Linux on Raspberry Pi devices. Installation on a virtual machine (VM) is also considered, as it can be useful to install XWare on a VM for testing purposes.

Raspberry Pi OS (previously Raspbian) is a debian-based Linux installation made specifically for Raspberry Pi devices. Using a Raspberry Pi or any other low cost computer currently requires a monitor and a mouse to operate XWare.

# Raspberry Pi

1. Download the ‘Raspberry Pi OS (32-bit) with desktop’ image from https://www.raspberrypi.org/downloads/raspberry-pi-os/

<p align="center"> <img src="img/rpi-os-image.png" width="50%" heigth="50%"> </p>

2. Extract the downloaded ZIP, and use _Balena Etcher_ or other burner software to write the resulting image to a Micro SD card: https://www.balena.io/etcher/

3. Insert the SD card in a Raspberry Pi, connect a monitor and turn it on.

4. Boot up the Raspberry Pi or the Virtual Machine and follow the screen prompts to finalize the installation of Raspberry OS. Note that a real Raspberry will require an HDMI monitor and keyboard/mouse for the initial setup.

<p align="center"> <img src="img/rpi-os-welcome.png" width="50%" heigth="50%"> </p>

5. Make sure to properly setup an Ethernet or WiFi internet connection, as this will be required for data transmission and for installing the necessary packages.

6. After setup is complete, make sure to update the list of packages and package sources in the Raspberry. To perform many operations in Linux, the *terminal* is needed. Open a terminal window by clicking on this icon in the taskbar: 

<p align="center"> <img src="img/rpios-cmd.png" width="40%" heigth="40%"> </p>

Then, type and execute the following command to update package lists:

```
sudo apt-get update
```
This will make sure that you are able to download any required packages in the future. Optionally, you can also update all currently installed packages to their latest version - this is optional and might take a few minutes:
```
sudo apt-get upgrade
```

# Virtual Machine

1. Download the ‘Debian Buster with Raspberry Pi Desktop’ image from https://www.raspberrypi.org/downloads/raspberry-pi-desktop/

<p align="center"> <img src="img/rpi-desktop-image.png" width="50%" heigth="50%"> </p>

2. Download and install a virtual machine software. VMWare Tools is free for personal non-commercial use, but any VW software will suffice: https://www.vmware.com/products/workstation-player.html

3. Create a new virtual machine with the .ISO file you downloaded mounted. If prompted, indicate that you are installing a *Linux Debian 10* operating system. If asked to allocate a given amount of system memory, XWare has been tested to run on as little as _2GB of RAM_ and _8 GB of storage_. A virtual machine in VMWare might look like this:

<p align="center"> <img src="img/vmware-setup.png" width="40%" heigth="40%"> </p>

4. Start the Virtual Machine. Select the *Graphic Install* option using the arrow keys and Return key. After that, use a mouse and keyboard to go through the installation process.

<p align="center"> <img src="img/vmware-install.png" width="50%" heigth="50%"> </p>

5. You will be asked to set up partitions on disk. Select the options (Guided - use entire disk), (select the only available disk), (All files in one partition), (Finish partitioning and write changes to disk), (Write changes to disk). Exact naming might change depending on the verion of RPi OS that i being intalled.

<p align="center"> <img src="img/vmware-partitioning.png" width="50%" heigth="50%"> </p>

6. The OS will begin installing on the virtual machine. If prompted to install the *GRUB bootloader*, accept. Then, select */dev/sda* as the GRUB install location. The system will ask for a reboot, after which Raspberry Pi OS will be ready to use in the virtual machine.

7. After setup is complete, make sure to update the list of packages and package sources in the Raspberry. To perform many operations in Linux, the *terminal* is needed. Open a terminal window by clicking on this icon in the taskbar: 

<p align="center"> <img src="img/rpios-cmd.png" width="40%" heigth="40%"> </p>

Then, type and execute the following command to update package lists:

```
sudo apt-get update
```
This will make sure that you are able to download any required packages in the future. Optionally, you can also update all currently installed packages to their latest version - this is optional and might take a few minutes:
```
sudo apt-get upgrade
```

8. *For VMWare users:* Virtual machine software usually includes an optional installer to better integrate the client (virtual Linux) and the host (most likely Windows or Mac OS). In the case of VMWare, *VMWare Tools* allows a user to share the copy/paste functionality between client and host. To install VMWare Tools, run the following command in the terminal:

```
sudo apt-get install open-vm-tools-desktop
```

9. Shut down and then turn on the Linux virtual machine. Copy/paste functionality and window resolution scaling should now be enabled.