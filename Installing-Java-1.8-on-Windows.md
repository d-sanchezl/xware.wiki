OM2M requires the use of Java 1.8, or simply Java 8 for short. The OM2M documentation explicitly states incompatibility with other versions of Java; if you have a newer version of Java, you must install Java 1.8 alongside your current installation.

If you are unsure of whether your computer has Java, or if it is the correct version, run the ```java -version``` command in a command prompt window. If the resulting text indicates a 1.8 installation of Java, skip the steps on this page.

<p align="center"> <img src="img/windows-java-version.png" width="60%" heigth="60%"> </p>

1. Download the latest Java 8 JDK by going to https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html and selecting the appropriate .exe file, which is most likely the Windows x64 version. You will need to create an Oracle account or use an existing one.

* Note: at the time of writing, the correct version for Windows x64 installations is the "jdk-8u281-windows-x64.exe" file.

2. Execute the downloaded .exe file, leaving the default options - you may change the install location if desired.

3. Test the success of the process by running the following in a command line window: ```java -version```

4. If this command does not yield the results in the image at the start of this page, but rather state that the ```java``` command was not found, manually add the Java install directory to the PATH variable. For a guide on adding a directory to PATH as found in Stack Overflow, [click here](https://stackoverflow.com/a/44272417).