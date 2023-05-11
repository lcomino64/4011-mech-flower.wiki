Welcome to the 4011-mech-flower wiki!

# Introduction
Welcome to our project repository for the Indoor Air Quality Mechanical Plant Avatar. This innovative project seamlessly blends environmental science, technology, and art to create a responsive physical model that depicts air quality in real time.

The project utilizes the Thingy:52, an easy-to-use sensor development kit from Nordic Semiconductor, to measure indoor air quality. The sensor's readings are then used to control a mechanical flower inspired by [Blooming Marvelous Flower Lamp](https://www.instructables.com/Blooming-Marvelous-Flower-Lamp/). The behavior of the flower mimics that of a real plant, reacting to the air quality in its environment; the petals of the flower will open when the air quality is good and close when it is poor.

The Thingy:52 communicates via Bluetooth to an Argon, a powerful Wi-Fi enabled development kit ideal for connecting things to the cloud. The Argon then relays the data to a PC, where a user-friendly dashboard (or a mobile app) provides a visual representation of the air quality and the status of the mechanical flower.

Our goal with this project is to raise awareness about the importance of indoor air quality while also demonstrating the possibilities of using embedded systems to create interactive, educational, and aesthetically pleasing devices. We believe that technology can play a crucial role in helping us understand and navigate our relationship with the environment.

In this GitHub repository, you will find all the code, resources, and documentation needed to understand our project and potentially create your own version. We encourage you to explore, provide feedback, and contribute to our ongoing efforts to merge technology with environmental consciousness.

This project is an excellent example of what can be achieved with the power of embedded systems, the creativity of design, and the significance of air quality. We hope it inspires others to use technology for promoting environmental health and awareness.

## System Overview
![342382310_1624910484652155_7208045074813603858_n](https://github.com/lcomino64/4011-mech-flower/assets/69455774/017252a9-a658-44aa-9d4b-b87f573df80f)

## Sensor Overview
### CCS811
The CCS811 is a low-power digital gas sensor solution, which integrates a metal oxide (MOX) gas sensor to detect a wide range of Volatile Organic Compounds (VOCs) for indoor air quality monitoring, with a microcontroller unit (MCU) producing an equivalent CO2 (eCO2) reading.  The equivalent CO2 (eCO2) output range for CCS811 is from 400ppm to 8192ppm.

The CCS811 supports multiple measurement modes that have been optimized for low-power consumption during an active sensor measurement and idle mode extending battery life in portable applications.

## Communication Protocol
![Communication](https://github.com/lcomino64/4011-mech-flower/assets/69455774/9ad1305e-7dcd-457d-a201-2f24a91547fb)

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