OM2M requires the use of Java JDK 1.8, or simply Java 8 for short. The OM2M documentation explicitly states incompatibility with other versions of Java; if you have a newer version of Java JDK, you must install Java JDK 1.8 alongside your current installation.

*Note: Java JDK is NOT the same as standalone Java. If you have Java and do not know what Java JDK is, you must still follow these steps.

<p align="center"> <img src="img/windows-java-version.png" width="60%" heigth="60%"> </p>

1. Download the latest Java 8 JDK by going to https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html and selecting the appropriate .exe file, which is most likely the Windows x64 version. You will need to create an Oracle account or use an existing one.

* Note: at the time of writing, the correct version for Windows x64 installations is the "jdk-8u281-windows-x64.exe" file.

2. Execute the downloaded .exe file, leaving the default options - you may change the install location if desired.

3. Under the Java install directory, you will find two folders: one starts with "jdk" and another with "jre". Enter the "jdk" folder, then the "bin" subfolder". Add this bin directory to PATH. For a guide on adding a directory to PATH as found in Stack Overflow, [click here](https://stackoverflow.com/a/44272417).

3. Test the success of the process by running the following in a command line window: ```javac -version```