Welcome to the 4011-mech-flower wiki!

# Introduction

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
This KPI measures the immediacy and reliability of the connection between the Thingy:52 device, the ESP32, and the PC with the dashboard. It evaluates the system's ability to establish and maintain an uninterrupted Bluetooth connection in real-time, with minimal latency. This includes the time taken for the Thingy:52 to send air quality data to the ESP32, and for the ESP32 to relay this data to the PC. High instantaneous connectivity indicates an efficient, fast, and stable communication system, ensuring prompt reactions to changes in air quality and a smooth user experience on the dashboard. This can be quantified by measuring the delay in data transmission and the number of data packets lost during transmission.
### Power Consumption
This KPI quantifies the energy efficiency of the system. It measures the amount of power consumed by the system (Thingy:52, mechanical plant, and the server running the dashboard/app) over a specified period. The aim would be to optimize the system to use the least amount of energy while still performing effectively.