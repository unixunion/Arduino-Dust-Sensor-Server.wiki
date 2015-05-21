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

Flash the Arduino Dust Sensor sketch OR if you don't have the ethernet shield, see: https://gist.github.com/unixunion/83d95b283aa9ac040fb6

## Configure for Ethernet

If you have the ethernet shield, you can use the webui to configure the device. 
The default IP is 10.0.0.99, aim your browser at it and configure as desired.

Set the dust values as you have connected the sensor.

## Configure for Serial only

If you don't have the ethernet shield, you can use this simpler sketch like: https://gist.github.com/unixunion/83d95b283aa9ac040fb6

Set the pin values as you have connected the sensor.

## Sensor Reading

### Ethernet

#### Polling
The URI /sensor will invoke and return the current dust value from the sharp sensor

#### Pushing
Every 60 seconds, the arduino will send a TCP packet to the forward address:port you have configured. you can use https://github.com/unixunion/arduino-wsgrapher as a server, see the _tcp socket_ example in wsgrapher README.

### Serial

If you are using the simple sketch without Ethernet, you need to use serial to read the values. wsgrapher can read the from serial too! see the _serial port_ example in wsgrapher README.

## HTML Graphing with wsgrapher

You can deploy https://github.com/unixunion/arduino-wsgrapher on a raspberrypi and use that to either plot the data from network or serial port.

simply clone the repo, then:

```
# create a new python virtual environment
virtualenv ~/py27
# install dependencies
pip install flask flask-socketio watchdog pyserial
```

See wsgrapher's readme for more info on running.