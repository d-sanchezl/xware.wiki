Once MQTT has been installed in at least two devices, cross-device communications can be tested. This test is very important, as it will allow a user to know if any XWare or otherwise MQTT errors come from an error in utilization or an underlying networking issue.

This next section details testing between two physical devices (e.g. two Raspberry Pi's, one Raspberry and one Windows). The section that follows indicates how to enable and test a connection between a virtual Raspberry client (Virtual Machine) and its Windows host.

# Between two physical devices

1. Enable the MQTT server in the device you desire. If unsure, the device with the highest processing capabilities should act as a server, while low powered devices should be gateways (devices where sensor data is gathered to be later sent to the server).

* If the server is a Raspberry Pi, nothing needs to be done - the MQTT server is active by default. If the server is a Windows machine, activate the server in a Command Prompt as shown [[here|Installing-MQTT-on-Windows#summary]].

2. Activate a subscription in one device in a command prompt / terminal, with for example:

```
mosquitto_sub -h [IPADRESS] -t "Test"
```

* In the [IPADRESS] field, type the IP address of the device where the server is located. On Linux, hover your mouse cursor over the Networks icon in the top-right corner of the screen, or by typing ``ìfconfig``` on a terminal. On Windows, verify this IP address by using ``ìpconfig``` on a different command prompt window.

* If the device with the server is the local device, you can type ```localhost``` instead of the IP address

3. Publish a message to this topic from a different device, opening a command prompt / terminal there and typing:

```
mosquitto_pub -h [IPADRESS] -t "Test" -m "This message comes from another device"
```

4. If the subscribed device receives the message, cross-device communication has been successfully tested. Otherwise, try these troubleshooting steps:

## Troubleshooting

* Make sure that MQTT pub/sub functionality works in a single device, by using the previous commands on two command windows inside a single device.

* Make sure that both devices are connected to the same network (e.g. they are both connected to the same WiFi network)