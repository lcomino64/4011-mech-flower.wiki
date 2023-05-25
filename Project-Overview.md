# Overview

The purpose of this project was to produce a functional indoor air quality mechanical plant avator. The project utilizes the Thingy:52 sensor development kit from Nordic Semiconductor, to measure indoor air quality. The sensor's readings are then used to control a mechanical flower inspired by [Blooming Marvelous Flower Lamp](https://www.instructables.com/Blooming-Marvelous-Flower-Lamp/).

The behaviour of the mechanical flower is to correspond with the perceived air quality of the room where it's petals are to open pro-rata air quality score (the petals of the flower will open when the air quality is good and consequently close when it is poor). Further, it is to display blue and red LEDs for good and bad air quality respectively. A web dashboard user interface is produced to view the system status where features of manually setting air quality score and visualising plots depicting individual sensor values alongside the calculated air quality score are implemented.

The Thingy:52 communicates via Bluetooth to an Argon, a Wi-Fi enabled development kit, which then relays the data to a PC. Here, a user-friendly dashboard (or a mobile app) provides a visual representation of the air quality and the status of the mechanical flower.

In this GitHub repository, you will find all the code, resources, and documentation utilised and produced within our project. Overall, it was a pleasure working on this project and it provided us an excellent example of what can be achieved through embedded systems and it's ability to produce interactive integrated systems to solve real world problems.

# Equipment
1x Nordic Semiconductor NRF52840 USB dongle

1x Nordic Thingy:52 Prototyping Platform


# Key Performance Indicators

