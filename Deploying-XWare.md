## Requirements
To deploy XWare, you need:
* One or more _Gateway_ devices that have Linux (Raspberry OS) and MQTT installed, along with the required Python MQTT libraries.
* One _Server_ device running either Windows or Linux, which has MQTT, Python, MQTT Python libraries, Oracle Java JDK 1.8, and OM2M installed.
Please check the main wiki page for information on their requirements.

Once your _Gateway_ device(s) and your _Server_ device are ready, your physical configuration should look something like this:
<p align="center"> <img src="img/xware-physical-config.png" width="50%" heigth="50%"> </p>

## Downloading XWare
Once all requirements are set, you must download the XWare code. Note that not all the devices need all of the code, so feel free to download it once and then distribute specific files to each device.

1. To download XWare, either use git commands to clone the entire ```xware``` repo, or use the code download button on the main page of the repo:
<p align="center"> <img src="img/xware-manual-download.png" width="50%" heigth="50%"> </p>

2. Among the downloaded files, you will find three folders: clients, libraries, and xrepo_integration. This last folder deals with the integration with XRepo, another open-source, PHM-related project [that can be found here.](https://github.com/SELF-Software-Evolution-Lab/StandardIoTDataManager).To use XWare only, we are interested in the **clients** and **libraries**.

3. You must copy all the library files, plus the ```xware_mqtt_gateway.py``` client file, onto **a single folder** on each _Gaterway_ device.

4. Now copy all the library files, plus the ```xware_server.py``` client file, onto **a single folder** on the _Server_ device.

## Configuring XWare
Now that all necessary dependencies and files are found on each device, you must configure some settings specific to your scenario:

1. **Gateway**: the following parameters at the start of the ```xware_mqtt_gateway.py``` file on each Gateway should be changed:

<details><summary>Click to expand parameter list</summary>
<p>

===========================

* F: sampling frequency you wish to capture data with. The XWare Gateway code will request a signal value from any sensor at this rate.

* t: time length of each individual "sampling". With sampling, we refer to the set of data values that will be sent as a message block from the Gateway to the Server, to eventually become an individual .csv file.

* T: time period between the samplings. If (for example) a sampling time length "t" had 2 seconds, and the time period "T" was 5 seconds, then XWare Gateway would spend 2 seconds capturing data and 3 seconds waiting for a total period of 5 seconds.

* valueConversion: multiplier to be applied to every incoming sensor value before being sent to the Server. This is useful when a sensor returns values in voltage that need to be converted to the final physical unit by using a known sensitivity. If you wish to capture sensor values as they are, set this to 1.

* deviceTag: a label that identifies what sensor device is providing the incoming data. Useful if a single Raspberry has multiple instances of ```xware_mqtt_gateway.py``` running, one for each sensor. This label is assigned to each message and can be recovered by XRepo Server.

* sensorTag: a label that identifies what sensor value should be assigned to the incoming data. Useful if a single sensor provides multiple measurements (x, y, and z acceleration for example) and multiple instances of ```xware_mqtt_gateway.py``` are running, one for each measurement. This label is assigned to each message and can be recovered by XRepo Server.

* deviceName: a label that identifies this Gateway device. Useful if multiple Gateway devices are connected to the same Server. This label is assigned to each message and can be recovered by XRepo Server.

* brokerAddress: the IP of the device where XWare Server is running. Failing to set this correctly will yield connection errors.

* samplesLocation: the folder where the data files for a simulated data acquisition are found. This setting is unnecessary if using a real, physical sensor. More details on the [Simulated acquisition](#simulated-acquisition) section of this page.

===========================

</p>
</details>

2. **Server**: the following parameters at the start of the ```xware_server.py``` file on the Server should be changed:

<details><summary>Click to expand parameter list</summary>
<p>

===========================

* csvLocation: the folder where all data coming from the different Gateways will be stored as .csv files. If the Server is a Windows machine, make sure to use ```/``` as a separator, even if Windows itself uses ```\```.

* logLocation: the folder where data logs will be saved. These logs include ```timer.txt```, where the time taken for each sampling cycle from each Gateway device is recorded, and ```log.txt```, which holds all other log messages.

* timePrecision: digits after the decimal point of "seconds" with which timestamps should be stored. Make sure that this is congruent with the sampling frequencies of the Gateways; if the Gateway with the highest sampling rate has ```F = 10000```, this time precision should be _at least_ of 1/10000 = 0.0001 -> 4 decimal digits.

* valuePrecision: digits after the decimal point of the sensor values with which values should be stored.

===========================

</p>
</details>

3. **Gateway**: configure the data acquisition in the ```xware_mqtt_gateway.py``` file. Somewhere in the file, you will find the following line (feel free to use Ctrl+F to find it):

```value = getValueFromTxt()```

* This "getValueFromTxt()" function reads a single value from a txt file instead of obtaining a value from a sensor, to perform a simulated acquisition; more information on this on the [Simulated acquisition](#simulated-acquisition) section of this page.

* If using a real, physical sensor, replace this line with whatever code is required to capture the current reading of the sensor and store it as a single value in the "value" variable. This function is called F times per second, so a frequency of 1000 will call this code block 1000 times and record 1000 values every second.

# Simulated acquisition
This section pertains to the use of a file with data values for data acquisition as opposed to using a real sensor. This can be useful in testing or proof-of-concept scenarios. If you will use a real sensor, feel free to skip this and go to the [next section](#executing-xware-gateway-and-xware-server).

When performing a simulated acquisition, XWare Gateway will 'collect' data by reading a single line in a txt file or group of txt files every time the ```getValueFromTxt()``` function is called; meaning, F times per second. The following considerations apply:

<details><summary>Click to expand the list of considerations for simulated acquisitions</summary>
<p>

===========================

* XWare will read all simulated acquisition .txt files in sequential order, depending on their filename. If XWare runs for long enough to read through each line of each file, it will loop back to the first line of the first file and continue the simulated data acquisition.

* The separation of files *does not* assure that they will be separated in the same way by the Server. Files are created in the server by ensuring that each message (and therefore, each resulting .csv file) carries F\*t values, regardless of how many values are found on each simulated acquisition .txt file. If you wish to ensure the equivalence of files between the simulated acquisition .txt files and the resulting .csv files, make sure that each .txt file contains **exactly** F\*t values.

* These simulated acquisition .txt files must have a two-column structure (two numbers separated by a tab ```\t``` character on each line). The first number would belong to time, which is ignored by XRepo Gateway; XRepo Server dictates the timestamps of all incoming values to ensure the synchronization of time between all Gateways. The second number is the value that is read as a simulated sensor value. An example of a properly made simulated acquisition file follows:

```
0	0.029651
0.001	0.166411
0.002	-0.111254
0.003	0.028057
0.004	-0.018487
0.005	0.102016
0.006	0.434513
0.007	-0.213267
0.008	0.031244
0.009	-0.042396
```
(taken from the uniandes-polimi-unbalanced-shaft-dataset repository, found [here](https://github.com/d-sanchezl/uniandes-polimi-unbalanced-shaft-dataset))

* Here, the values in the first column are ignored, while the values in the second column are sent to the Server, which then applies any selected ```valueConversion``` to them and stores them as .csv files.

===========================

</p>
</details>

# Executing XWare Gateway and XWare Server

1. First, make sure that both the MQTT broker and the OM2M server are running on the Server device (e.g. Windows):
<p align="center"> <img src="img/mqtt-om2m-servers.png" width="65%" heigth="65%"> </p>

2. Execute the ```xware_mqtt_gateway.py``` file in the Gateway, either through a terminal or via Thonny. You should get a block of text similar to this (depending on your chosen parameters):

```
Selected sampling frequency is 900 Hz
Selected sampling time is 2 s
Selected sampling period is 6 s
Press Return to begin...
```

3. Execute the ```xware_server.py``` file in the Server, either through a terminal or via Thonny. If at least one Gateway is not running in the same network, you will get an error. You should get a block of text similar to this:

```
deviceName	Flight	CSV
gateway is active
```

4. In the Gateway, press Return while either the terminal or Thonny are active. The gateway will start sending messages to the server, which will begin to save them as .csv files.

* In the Gateway, you will see messages such as this (indicating that messages are being sent):

```
Begin cycle!
Done reading data! Sending buffer...
Done sending data! Waiting for next period...
```

* In the Server, you will get messages indicating the arrival of data and the creation of new .csv files:

```
device_test CSV file created
device_test	2.5258963108062744	2.5462687015533447
```

* These two numbers refer to the timestamp where the message arrived at the Server and the timestamp at which the .csv creation finished, respectively. For this example, the sampling itself took 2 seconds, so these numbers allow for the calculation of the flight time (2.526-2=0.526 seconds) and the .csv creation time (2.546-2.526=0.02 seconds).

5. As this process continues, verify that new files are appearing in the Server in the folder specified by ```csvLocation```.

6. Congratulations! You have properly deployed XWare. If XWare does not function properly, consider verifying the following steps:

## Troubleshooting

* MQTT, Java, and OM2M were verified as per the instructions of each installation guide.
* The brokerAddress variable was configured properly in the Gateway.
* XWare Server is not trying to save .csv files to a location that it might not have rights to, like Program Files.
* Always make sure that any message transfer process in OM2M is completed successfully by terminating XWare Gateway BEFORE XWare Server, and only terminating XWare Server after the last received message is processed into a .csv file. If a previous transfer was terminated prematurely, it will cause XRepo Server to not start. If this is the case, follow these instructions to clean any lingering OM2M data from previous transfers:

<details><summary>Click to expand the details on cleaning up OM2M</summary>
<p>

===========================

1. First, open ```http://127.0.0.1:8080/webpage``` in your web browser.

2. Now, identify any applications (the items in the list) which might have unprocessed messages (messages sent by a Gateway but never read by XWare Server). For this, click on the potential culprit application, and then click on the "sampling" and "event" containers. If they do not contain sub-items, this application is clean. If they contain items, it means that a message was sent but never processed.

3. If an application is not "clean", meaning it has lingering messages, it must be deleted. To delete an application, create a new file with the following python code, and run it from any Gateway device (make sure the library files are on the same folder):

* Remember to replace the value of the brokerAddress variable with the IP of your Server device where OM2M is running.

```python
# Functions adapted from jairoseros' work:
# https://github.com
# /SELF-Software-Evolution-Lab/Adaptive-Architecture-for-Transient-IoT-Systems

# Import necessary packages
import paho.mqtt.client as mqtt # MQTT
import os # To create and manage directories
import time # To time sending intervals

# Import xware libraries
from xware_lib_om2m import *
import xware_globals

#====================
# USER PARAMETERS

deviceName = 'SampleDevice'

#====================
# MQTT OM2M PARAMETERS

# Message timers
waitTime = 0.1
retryWaitTime = 1
maxWaitTime = 6

# OM2M addresses
authOM2M = 'admin:admin'
to_app  = '/in-cse/in-name'
topicReq = '/oneM2M/req/'+deviceName+'/in-cse/json'
topicResp = '/oneM2M/resp/in-cse/'+deviceName+'/json'
brokerAddress = '192.139.32.60' # Replace with your Server IP

#====================
# MQTT CONNECT TO OM2M
client = mqtt.Client(deviceName, userdata = topicResp)
client.on_message = onMessageMQTT
client.on_connect = onConnectMQTT
client.connect(brokerAddress)
client.loop_start()

#====================
# SEND MESSAGE
payload = deleteApplicationPayload(authOM2M,to_app+'/'+deviceName,'123456')
sendAndWaitMQTT(client,topicReq,payload,waitTime,retryWaitTime,maxWaitTime)
```

* Make sure to replace the value of the ```deviceName``` variable with the name of the application you wish to delete.

4. Repeat this process for all applications you wish to delete.

===========================

</p>
</details>