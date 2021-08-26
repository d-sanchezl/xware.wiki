Welcome to the XWare wiki!

Here you may find guides on using XWare, along with step-by-step guides on installing all required dependencies.

* If you do not require the full XWare (MQTT+OM2M) functionality, these guides will bring you to a point where you can write simple python code for MQTT communications between devices.

* For a more robust communications solution, information on deploying XWare to Gateway and Server devices is also given.

<p align="center"> <img src="img/xware-physical-config.png" width="50%" heigth="50%"> </p>

## Requirements

### Installing Linux

XWare operates on a Linux environment. Guides to install Raspberry Pi OS (a flavor of Linux) are included here:

[[Linux on a Raspberry Pi|Installing-RPi-OS#raspberry-pi]]\
[[Linux on a Virtual Machine|Installing-RPi-OS#virtual-machine]]

### Basic Requirements

Enabling MQTT functionality to a point where a user might use their own python code to network multiple devices requires the following:

[[MQTT for Linux|Installing-MQTT-on-Linux]] ([[instructions for Windows|Installing-MQTT-on-Windows]])\
[[Testing MQTT comunication|Testing-MQTT-between-multiple-devices]]\
[[Using MQTT with Python|Using-MQTT-with-Python]]

### XWare Requirements

Besides MQTT and Python, XWare has other dependencies that must be installed on the Server device. This includes OM2M functionality, which itself requires Java.

Java 1.8<sup>1</sup> for Linux ([[instructions for Windows|Installing-Java-1.8-on-Windows]])\
OM2M installation for Linux ([[instructions for Windows|Installing-OM2M-on-Windows]])

<sup>1</sup> Note that Oracle Java JDK 1.8 is required; OpenJDK or later versions of Java JDK are unsupported.

## XWare Tutorial

[[Deploying XWare Gateway and Server|Deploying-XWare]]


