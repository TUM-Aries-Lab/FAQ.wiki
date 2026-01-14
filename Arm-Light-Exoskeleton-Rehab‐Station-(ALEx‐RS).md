## General Usage
<details>
<summary>Start-up</a></summary>
First, do not sit yourself or anyone else in the ALEx before the device is on and the arms are up and callibrated.
To start and use the device. Turn on the power switch in the back. The control panel lights will blink. Wait for just the green light to press "start." If there is an error and the red light turns on, switch the device off for a few minutes and try again. After pressing start, the GUI will come up automatically on the ALEx computer. At this time, you may also pull  up the GUI on the second computer. The launch file, lanciatutto.bat is located in the folder alextrasloco. Wait for both GUIs to indicate that the device is connected. Finally, start both arms and wait for them to finish calibrating.
</details>

<details>
<summary>Shut-down</a></summary>
Before closing the GUIs, it is VERY IMPORTANT to TURN OFF THE ARMS. If this is not done, the arms will lose power and crash. A good fail safe is to keep both GUIs up and running during use. If one is accidentally exited, then the other will keep the arms on. To shut-down the ALEx, you must first turn off rehab mode if it is on. Then, turn off the arms. After the arms are fully rested, you may exit the GUIs and shut down both computers. Finally, be sure to turn off the power switch in the back of the ALEx.
</details>

<details>
<summary>Wearable Robotics Applications</a></summary>
There are a few out-of-the-box applications that may be used with the device. These are accessible via the GUI on the ALEx computer in the drop down menu.
</details>

<details>
<summary>ARIES Lab Applications</a></summary>
Any application made in the lab is run from the secondary computer. 
</details>

<details>
<summary>Coding for ALEx</a></summary>
Control and sensing for the ALEx is done completely through the ALEX and share class files. The share class provides the functions to directly access the sensors and actuators of ALEx. The ALEX class is a user friendly interface for developing applications with access to ALEx. For safety, it instantiates a singleton for communication with the device. Please only use the ALEX class to access ALEx in your code. If the ALEX class does not provide a function, which is needed for your application, edit the class file to access the share class to suit your needs.     
</details>

<details>
<summary>Coordinate System and Array Indexing</a></summary>
to be updated.   
</details>

## Known Issues
<details>
<summary>Device Fault</a></summary>
Sometimes the ALEx will experience a fault. The arms will drop and the GUI will read "fault" where the "arm on" indicator should be. To rectify this, close all of the GUIs and programs related to the ALEx and turn of the ALEx itself. Wait one minute. Then restart the system and check that it can connect to both computers.
</details>

<details>
<summary>Trouble Connecting</a></summary>
If you experience trouble connecting the second computer to ALEx, ensure that 1) it is not connected to the internet or other network via ethernet, 2) the firewall is turned off, and 3) the IP address is correct.
</details>