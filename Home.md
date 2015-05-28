# Arduino DAQ Wiki
This Data Acquisition (DAQ) software was system written to both control and record data for a bi-propellant liquid rocket engine that uses kerosene and nitrous oxide. The software in this repository is written for an [Arduino Yun](#hardware).  It really contains two seperate pieces of software: an [Arduino sketch](#arduino-sketch) run on the AVR microcontroller and an [HTML page](#html-webpage) run on the OpenWrt Linux server.

[Software Link](#software)

## <a name="software"></a>Software
#### <a name="arduino-sketch"></a>Arduino Sketch
The Arduino sketch uses Arduino's bridge library written for the Yun.  The AVR microcontroller and the OpenWrt communicate using a REST API.

#### <a name="html-webpage"></a>HTML Webpage
![DAQ webpage user interface](https://github.com/mar8919/Arduino_DAQ/blob/master/Documentation%20Resources/DAQ_Interface_Screenshot.png?raw=true)

## <a name="hardware"></a>Hardware
#### <a name="enclosure"></a>Enclosure
![Outside DAQ box](https://github.com/mar8919/Arduino_DAQ/blob/master/Documentation%20Resources/DAQ_Hardware_External.jpg?raw=true)

The enclosure is a plastic project box with holes drilled in the side two mount female connectors.  Two types of connectors were used: XT60 connectors for control (solenoids and an ignitor), and DIN connectors for sensors (pressure transducers and a load cell).

#### <a name="yun-and-custom-pcb-shield"></a>Yun and Custom PCB Shield
![Inside DAQ box](https://github.com/mar8919/Arduino_DAQ/blob/master/Documentation%20Resources/DAQ_Hardware_Internal.jpg?raw=true)

The PCB (printed circuit board) contains MOSFETs to drive the solenoids, a 24-bit ADC to read thrust data from the load cell, and an igniter circuit that allows arming and testing.


## <a name="results"></a>Results
Link to a video of our first successful static fire:

<a href="https://youtu.be/0Ua8QxwoF-g" target="_blank">
<img src="https://github.com/mar8919/Arduino_DAQ/blob/master/Documentation%20Resources/Static_Fire_Still.PNG?raw=true">
</a>