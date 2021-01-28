# Installation

1 - To install MQTT (or almost any package) in Linux, the *terminal* is needed. Open a terminal window by clicking on this icon in the taskbar: 

<p align="center"> <img src="img/rpios-cmd.png" width="40%" heigth="40%"> </p>

2 - Install *mosquitto* (the MQTT implementation that will be used) along with *mosquitto-clients* with the command:

```
sudo apt-get install mosquitto mosquitto-clients
```

3 - Now that the MQTT broker is installed, enable auto startup with the command:

```
sudo systemctl enable mosquitto
```

# Verification

(Under construction)