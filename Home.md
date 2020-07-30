## For Ubuntu:

The following has been tested on Ubuntu 18.04 and an Arduino Uno.  It will compile grbl from source code and flash it to your Arduino.  

On a brand new ubuntu box, the install process goes like this:

1) install the avr build tools by running:
```
sudo apt-get install arduino-core make
```

2) Compile the GRBL source code and create the firmware file:
```
cd ~/workspace/grbl ## or a location you want to download the source code to.
sudo make
```

3) To flash the firmware to your Arduino Uno, plug the Arduino in using the USB cable (Confirm that the device is located at /dev/ttyACM0 and run the following command:
```
sudo PROGRAMMER="-c arduino -P /dev/ttyACM0" make flash
```
That's it, the firmware should now be installed on your Arduino.