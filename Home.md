# Arduino Dust Sensor HowTo

## Requirements

* Arduino UNO
* Arduino Ethernet / Wifi Shield ( optional )
* Sharp GP2Y1010AU0F Dust Sensor
* 220uf capacitor
* 150ohm resistor

## Wiring

![](https://raw.githubusercontent.com/unixunion/Arduino-Dust-Sensor-Server/master/wiki/connector.jpg)

![](https://raw.githubusercontent.com/unixunion/Arduino-Dust-Sensor-Server/master/wiki/circuit.gif)


    Sharp pin 1 (V-LED)   => 5V (connected to 150ohm resister)
    Sharp pin 2 (LED-GND) => Arduino GND pin
    Sharp pin 3 (LED)     => Arduino pin 2
    Sharp pin 4 (S-GND)   => Arduino GND pin
    Sharp pin 5 (Vo)      => Arduino A0 pin
    Sharp pin 6 (Vcc)     => 5V

## Firmware

Flash the Arduino Dust Sensor sketch

## Configure Ethernet Shield

If you have the ethernet shield, you can use the webui to configure the device. 
The default IP is 10.0.0.99, aim your browser at it and configure as desired.

## Configure Without Ethernet Shield

If you don't have the ethernet shield, you can use this simpler sketch like: https://gist.github.com/unixunion/83d95b283aa9ac040fb6

## Sensor Reading

### Ethernet

The URI /sensor will invoke and return the current dust value from the sharp sensor

### Serial

If you are using the simple sketch, you will use serial to read the values.

## HTML Graphing

You can deploy https://github.com/unixunion/arduino-wsgrapher on a raspberrypi or something and use that to either plot the data from network or serial port.

See wsgrapher's readme for more info.
