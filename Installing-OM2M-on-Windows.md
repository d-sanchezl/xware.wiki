## Firewall considerations

When installing OM2M, you might be asked to allow the *om2m* program to communicate past your firewall. *Make sure to allow om2m communication rights*, otherwise issues will come up. You may allow om2m to communicate only on *private* or only on *public* networks.

# Installation

At the time of writing, the pre-compiled versions of OM2M available on the OM2M website do not include the MQTT plugin. We will compile OM2M ourselves, which requires both Apache Maven and Git.

1. First, download Apache Maven by entering their download page (https://maven.apache.org/download.cgi) and, under Files, downloading the "Binary zip archive". Use the link under the "Link" column:

<p align="center"> <img src="img/windows-maven-download.png" width="50%" heigth="50%"> </p>

2. Extract this zip file, and move the "apache-maven-X.Y.Z" folder to a directory of your liking. Now add " apache-maven-X.Y.Z **\bin** " folder to the PATH variable. For a guide on adding a directory to PATH as found in Stack Overflow, [click here](https://stackoverflow.com/a/44272417). If you move the location of the "apache-maven-X.Y.Z" folder, you will have to change the PATH variable.

3. Verify that Maven was installed properly by typing ```mvn -version``` in a command window.

<p align="center"> <img src="img/windows-maven-check.png" width="70%" heigth="70%"> </p>

4. Now, Install Git by going to their download page (https://git-scm.com/download/win) and downloading the installer for your Windows version (most likely, "64-bit Git for Windows Setup").

5. At one point, you will be asked to select components. Feel free to disable "Windows Explorer integration" if you do not wish to see Git options whenever you right-click a Windows folder:

<p align="center"> <img src="img/windows-git-components.png" width="40%" heigth="40%"> </p>

6. You will be asked to choose the default editor used by Git; if you use a dedicated text editor (such as Atom or Notepad++) select that. Otherwise, select Notepad:

<p align="center"> <img src="img/windows-git-notepad.png" width="40%" heigth="40%"> </p>

7. Continue the installation while leaving all other options in their default state. Verify that Git was installed properly by typing ```git --version``` in a command window. If this verification fails, try manually adding the "bin" subfolder in the git installation directory to PATH.

<p align="center"> <img src="img/windows-git-check.png" width="35%" heigth="35%"> </p>

8. Now we must clone the OM2M repository, which simply means to download the OM2M source by using git. In a command window, enter the command:

```git clone https://git.eclipse.org/r/om2m/org.eclipse.om2m```

* This will create a "org.eclipse.om2m" folder in the "default" Command Prompt location, which is usually C:\Users\\[username].

9. Enter the "org.eclipse.om2m" folder and go into the "org.eclipse.om2m.site.in-cse" subfolder, and open the “om2m.product” file. When asked what program to open with, select Notepad or any other text editor.

10. In this file, look for a line that reads:
```<plugin id="org.eclipse.om2m.binding.http"/>```

* And **add** this new line below it:
```<plugin id="org.eclipse.om2m.binding.mqtt"/>```

<p align="center"> <img src="img/windows-om2m-product1.png" width="40%" heigth="40%"> </p>

* Then look for a line that reads:
```<plugin id="org.eclipse.om2m.binding.http" autoStart="true" startLevel="2" />```

* And **add** this below:
```<plugin id="org.eclipse.om2m.binding.mqtt" autoStart="true" startLevel="2" />```

<p align="center"> <img src="img/windows-om2m-product2.png" width="50%" heigth="50%"> </p>

* In both cases make sure to keep the proper indentation. Save the file and exit.

11. Finally, we must create a **new** Environment Variable and add the location of Java JDK. Enter the Environment Variables window, much as you would add a variable to PATH; but instead of **editing** the PATH variable, you must **create** a new variable. More detailed instructions can be found [here](https://kb.wisc.edu/cae/page.php?id=24500), courtesy of the University of Wisconsin-Madison. Use these parameters:

Variable name: ```JAVA_HOME```\
Variable value: ```C:\Program Files\Java\jdk1.8.0_281```

* If you installed Java elsewhere, use this other install location; just make sure to point to the JDK folder and not the JRE folder.

12. Open a new command window and use cd to change to your _org.eclipse.om2m_ directory. For example:

```cd C:\Users\User\org.eclipse.om2m```

* Then, begin the compilation process by typing:

```mvn clean install -DskipTests=true```

* Note that this requires an internet connection, despite already having cloned/downloaded the OM2M source. After a few minutes, the compilation should complete:

<p align="center"> <img src="img/windows-om2m-success.png" width="50%" heigth="50%"> </p>

13. Create a new OM2M folder wherever you like; the final, usable installation of OM2M will eventually be here. For this tutorial, we will use ```C:\Users\User\OM2M```.

14. Go to ```C:\Users\User\org.eclipse.om2m\org.eclipse.om2m.site.in-cse\target\products\in-cse\win32\win32``` and copy the "x86_64" folder found there to your new OM2M folder. Once there, rename it to "in-cse".

15. Go to ```C:\Users\User\org.eclipse.om2m\org.eclipse.om2m.site.mn-cse\target\products\mn-cse\win32\win32``` and copy the "x86_64" folder found there to your new OM2M folder. Once there, rename it to "mn-cse".

* Note: these last "x86_64" folders in steps 14 and 15 might be named differently if you use Windows x32.

16. After these operations, you should have a folder tree that looks as this:

```
> OM2M
  > in-cse
    > configuration
    > configurations
    > p2
    > plugins
  > mn-cse
    > configuration
    > configurations
    > p2
    > plugins
```

17. Go to ```C:\Users\[username]\OM2M\in-cse\configuration``` and open the ```config.ini``` file. Add the following lines at the end:

```
# MQTT config
org.eclipse.om2m.mqtt.ip=localhost
org.eclipse.om2m.mqtt.port=1883
org.eclipse.om2m.mqtt.username=null
org.eclipse.om2m.mqtt.password=null
org.eclipse.om2m.mqtt.timeout=20
```

*Note: you *must* replace the word "localhost" with the IP of your Windows machine, even if this is technically the local host. If your IP was, for example, 192.200.10.20:

```
# MQTT config
org.eclipse.om2m.mqtt.ip=192.200.10.20
org.eclipse.om2m.mqtt.port=1883
org.eclipse.om2m.mqtt.username=null
org.eclipse.om2m.mqtt.password=null
org.eclipse.om2m.mqtt.timeout=20
```

18. Perform the following checks to make sure everything was installed correctly:

A) Go to ```C:\Users\[username]\OM2M\in-cse\plugins``` and make sure the following file exists:

```org.eclipse.om2m.binding.mqtt_\[version number]```

B) Execute ```C:\Users\[username]\OM2M\in-cse\start.bat``` by double clicking it (this starts OM2M). Wait for it to start up and display ```osgi>``` as in the following image:

<p align="center"> <img src="img/windows-om2m-start.png" width="50%" heigth="50%"> </p>

* Now type ```ss mqtt```. You should get a confirmation that an MQTT plugin is running:

<p align="center"> <img src="img/windows-om2m-mqtt-check.png" width="50%" heigth="50%"> </p>

C) In a browser window, open the URL ```http://127.0.0.1:8080/webpage```; this is the OM2M interface. Enter the default user and password "admin" and "admin" respectively, and you should see an interface similar to this:

<p align="center"> <img src="img/om2m-login.png" width="30%" heigth="30%"> </p>
<p align="center"> <img src="img/om2m-default-screen.png" width="50%" heigth="50%"> </p>

19. OM2M installation is complete. You may close any remaining command prompt windows. To perform the following verification and to use XWare, you will need to install the "requests" python library. To install thiss library, you may use the following command in the command prompt:

```
pip3 install requests
```

# Verification

The following verification involves a second machine (the gateway) sending a command to OM2M in the host machine, via MQTT communication protocols.

* Each step is marked as (Windows Server) or as (Gateway) to identify if the step involves this Windows machine in which OM2M was just installed or the secondary Gateway device - most likely a Raspberry.

Correct functioning of this verification means that your machines are ready to run XWare Gateway and XWare Server.

1. **(Windows Server)** Open a new command window and start the MQTT server:

```mosquitto -c mosquitto.conf -v```

2. **(Windows Server)** Start the OM2M server by executing the following file:

```C:\Users\[username]\OM2M\in-cse\start.bat```

3. **(Windows Server)** Open the OM2M user interface by opening ```http://127.0.0.1:8080/webpage```

<p align="center"> <img src="img/om2m-default-screen.png" width="50%" heigth="50%"> </p>

4. **(Gateway)** Download all the python files from the **libraries** directory in the XWare repo to a location of your choosing.

* As there is no "download" button for single files in GitHub, you may **A)** clone the entire XWare repo via Git, or **B)** copy the contents of each file, paste them into two separate .py files, and save these files with the exact filenames that they have in the repository. Save both files to a location of your choosing in the Gateway.

5. **(Gateway)** On this same location, create a new python file with the following contents (it can have any name):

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

deviceTag = 'accelerometer'
sensorTag = 'vertical_accel'
F = 100
t = 1
T = 20
valueConversion = 1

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
brokerAddress = '192.128.6.70' # Replace with the IP of the Server (e.g. Windows) as a string

#====================
# MQTT CONNECT TO OM2M
client = mqtt.Client(deviceName, userdata = topicResp)
client.on_message = onMessageMQTT
client.on_connect = onConnectMQTT
client.connect(brokerAddress)
client.loop_start()

#====================
# SEND MESSAGE
payload = createApplicationPayload(authOM2M,to_app,'123456',F,t,T,valueConversion,deviceTag,sensorTag,deviceName)
sendAndWaitMQTT(client,topicReq,payload,waitTime,retryWaitTime,maxWaitTime)
```

6. **(Gateway)** On this file, find the ```brokerAddress``` variable (line 39) and replace it with the IP address of your Windows machine.

7. **(Gateway)** Run this python file. You should get no messages, but no python errors either.

8. **(Windows Server)** Return to the OM2M interface, and click on ```in-name```; this will update the page. You should see that a "SampleDevice" item has appeared at the end of the resource tree:

<p align="center"> <img src="img/om2m-SampleDevice-verification.png" width="50%" heigth="50%"> </p>

9. If this SampleDevice appears, you are now ready to deploy XWare, as all of its required dependencies (MQTT, Java, OM2M) have been installed. If this verification failed, check for the following issues:

* Verify that regular [[MQTT communication works properly|Installing-MQTT-on-Windows#verification]].
* Check that, in the C:\Users\\[username]\OM2M\in-cse\configuration\config.ini file, you replaced the ```localhost``` keyword with the IP of your Windows machine
* Make sure that you changed the ```brokerAddress``` variable value in the python code above.
* Double-check that this new python file is in the same folder as the ```xware_lib_om2m.py``` and the ```xware_globals.py``` files.
