The project consists of several boards which each need to be flashed. The following sections will outline the process for each board:

## Thingy52

Using a debugger such as the Segger Jlink EDU Mini, download the required firmware for the debugger and the board can be flashed like a typical Zephyr project, i.e.

```
west build -p always -b thingy52_nrf52832 pf/mobile
west flash
```

In tools there's a script that achieves this using west.

## nRF Dongle

Download nrfutil and install from https://www.nordicsemi.com/Products/Development-tools/nrf-util. 

Make sure the nrfutil command is now available in your terminal and that all the packages in the package list are installed. Doing this should then make the tools/flash_nrf.sh script automatically build and flash the code.

## Particle Argon & Crickit Shield

Using the factory firmware that comes preinstalled with Particle Argons, make sure the Argon itself is claimed by your particle account and is given credentials to access a WiFi network.

If you're Using Particle-cli, these commands will add the required dependencies:

```
particle library add Adafruit_Seesaw
particle library add ArduinoJson
particle library add HttpClient
```

The code in "pf/flower_base" should then be able to be flashed like a typical project, i.e.:

Compile the binaries for an Argon board via:
```
particle compile argon <flower base directory>
```

Flash the board, make sure the board is in DFU mode (yellow):

```
particle flash --usb argon_firmware.bin
```

## Circuit Playground

For simplicity, open this project in the Arduino IDE, and follow the errors from missing dependencies. They should be Adafruit's circuit playground library as well as IDE support for the board itself.

Verify the code then upload to the board via the IDE.
