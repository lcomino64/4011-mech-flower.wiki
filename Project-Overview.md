# Overview

The purpose of this project was to produce a functional indoor air quality mechanical plant avator. The project utilizes the Thingy:52 sensor development kit from Nordic Semiconductor, to measure indoor air quality. The sensor's readings are then used to control a mechanical flower inspired by [Blooming Marvelous Flower Lamp](https://www.instructables.com/Blooming-Marvelous-Flower-Lamp/).

The behaviour of the mechanical flower is to correspond with the perceived air quality of the room where it's petals are to open pro-rata air quality score (the petals of the flower will open when the air quality is good and consequently close when it is poor). Further, it is to display blue and red LEDs for good and bad air quality respectively. A web dashboard user interface is produced to view the system status where features of manually setting air quality score and visualising plots depicting individual sensor values alongside the calculated air quality score are implemented.

The Thingy:52 communicates via Bluetooth to an Argon, a Wi-Fi enabled development kit, which then relays the data to a PC. Here, a user-friendly dashboard (or a mobile app) provides a visual representation of the air quality and the status of the mechanical flower.

In this GitHub repository, you will find all the code, resources, and documentation utilised and produced within our project. Overall, it was a pleasure working on this project and it provided us an excellent example of what can be achieved through embedded systems and it's ability to produce interactive integrated systems to solve real world problems.

# Equipment
1x Nordic Semiconductor NRF52840 USB dongle

1x Nordic Thingy:52 Prototyping Platform

## System Overview
<img width="458" alt="image" src="https://github.com/lcomino64/4011-mech-flower/assets/110876587/5c18617a-8b91-4fb0-a14e-f1e0010bb8a5">

## Communication Protocol
<img width="980" alt="image" src="https://github.com/lcomino64/4011-mech-flower/assets/110876587/77e9c711-9753-45a5-97d5-f21f5f847c14">

## KPIs
### Air Quality Measurement Accuracy
This measures how accurately the Thingy:52 sensor device is able to measure the indoor air quality. This can be assessed by comparing the sensor's readings with a standard reference tool or another certified air quality measurement device.
### Mechanical Plant Reaction Time
This KPI measures the time interval between a change in air quality (as detected by the Thingy:52) and the corresponding reaction of the mechanical plant (either opening or closing of the petals). The aim would be to minimize this reaction time, demonstrating efficient and responsive control systems.
### Reliability of the Mechanical Plant
This KPI assesses the reliability of the mechanical plant in responding accurately to air quality changes. The plant should consistently open its petals when the air quality is good and close them when the air quality is poor.
### Instantaneous Connectivity
This KPI measures the immediacy and reliability of the connection between the Thingy:52 device, the Argon, and the PC with the dashboard. It evaluates the system's ability to establish and maintain an uninterrupted Bluetooth connection in real-time, with minimal latency. This includes the time taken for the Thingy:52 to send air quality data to the Argon, and for the Argon to relay this data to the PC. High instantaneous connectivity indicates an efficient, fast, and stable communication system, ensuring prompt reactions to changes in air quality and a smooth user experience on the dashboard. This can be quantified by measuring the delay in data transmission and the number of data packets lost during transmission.
### Power Consumption
This KPI quantifies the energy efficiency of the system. It measures the amount of power consumed by the system (Thingy:52, mechanical plant, and the server running the dashboard/app) over a specified period. The aim would be to optimize the system to use the least amount of energy while still performing effectively.

# Sensor Overview
## CCS811
The CCS811 is a low-power digital gas sensor solution, which integrates a metal oxide (MOX) gas sensor to detect a wide range of Volatile Organic Compounds (VOCs) for indoor air quality monitoring, with a microcontroller unit (MCU) producing an equivalent CO2 (eCO2) reading. The equivalent CO2 (eCO2) output range is from 400ppm to 8192ppm and eTVOC output range is from 0ppb to 1187ppb.

## HTS221
The HTS221 is a compact and efficient humidity and temperature sensor. It integrates a capacitive sensing element for humidity measurement and a band-gap temperature sensor. With a digital interface, it provides accurate humidity readings from 0% to 100% RH and temperature measurements from -40°C to +120°C. The HTS221 operates with low power consumption, making it suitable for various applications requiring reliable environmental monitoring.

