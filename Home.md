# Carbon Footprint and Air Quality Monitor

## Introduction
In a project competition focused on Climate Change, I developed the **Carbon Footprint and Air Quality Monitor**. The aim of this project is to help monitor air quality and track gases that contribute to environmental pollution. The device uses sensors to measure **Carbon Dioxide (CO2)**, **Methane (CH4)**, **Carbon Monoxide (CO)**, **Liquefied Petroleum Gas (LPG)**, and **temperature** and **humidity** levels. The data is displayed on a web server in real-time, providing important insights into air quality and raising awareness about harmful emissions.

## Objective
The **Carbon Footprint and Air Quality Monitor** project aims to create a simple, affordable device that measures and monitors harmful gases like **CO2**, **Methane**, **Carbon Monoxide**, and **LPG**, as well as temperature and humidity. By providing real-time data on air quality through a web interface, the project hopes to raise awareness about pollution and its impact on the environment, contributing to efforts in tackling climate change.

## Working
The **Carbon Footprint and Air Quality Monitor** operates using the **ESP32** microcontroller, powered through a USB connection. The project code is written in **C++** using the **Arduino IDE**.

The system includes the following sensors:
- **MQ135**: CO2 sensor
- **MQ4**: Methane sensor
- **MQ7**: Carbon Monoxide sensor
- **MQ9**: LPG sensor
- **DHT11**: Temperature and Humidity sensor

These sensors measure gas concentration and environmental conditions. The **ESP32** reads the sensor data, processes it, and displays the information on a web server hosted by the ESP32. The web interface, accessible via a Wi-Fi connection, shows real-time gas levels and alerts users when harmful thresholds are exceeded.

## Improvements

Several improvements can be made to enhance the **Carbon Footprint and Air Quality Monitor**:

1. **Eco-friendly Power Source**  
   Instead of powering the system through USB, eco-friendly and recyclable batteries (e.g., **lithium iron phosphate** or **nickel-metal hydride**) can be used. These batteries have a lower environmental impact.

2. **LCD Display for Local Monitoring**  
   An **LCD screen** can be added to the system for local monitoring, allowing users to access data instantly without needing a web connection. This can display temperature, humidity, and gas levels in real time.

3. **Database Integration for Data Storage**  
   By implementing a database, the collected data can be stored for long-term monitoring and analysis. This would be valuable for tracking trends in air quality over time.

4. **User Interaction via Buttons**  
   Buttons can be added to switch between different data types on the LCD screen, enabling users to view specific information (e.g., temperature, gas levels) based on their preferences.

5. **Sustainable 3D Printed Casing**  
   The current cardboard casing can be replaced with a custom design using **PLA** (polylactic acid), an environmentally friendly 3D printing material. This would improve durability and aesthetics while maintaining sustainability.

## Issues

One major limitation of the **Carbon Footprint and Air Quality Monitor** is the lack of sensor calibration, which results in inaccurate gas concentration values. Proper calibration requires exposing sensors to specific gases (CO2, Methane, CO, and LPG) for several hours, but this was not feasible due to:

- **Limited Access to Harmful Gases**  
  Access to specific harmful gases for calibration was unavailable, limiting the accuracy of the sensors.

- **Health and Safety Concerns**  
  Handling large amounts of hazardous gases without proper safety equipment poses significant health risks, making calibration impractical in this environment.

## Safe Gas Levels

To assess air quality, it is essential to compare the levels of gases measured by the system with established safe ranges. Below is a table showing safe levels for each gas, compared to measurements in Lahore and the levels recorded by the project.

| Name                | Safe Level Range (ppm) | Levels Measured in Lahore (ppm) |
|---------------------|------------------------|---------------------------------|
| Carbon Dioxide (CO2) | 400 - 1000             | 350 - 1500                      |
| Carbon Monoxide (CO) | < 50                   | 0.1 - 4.0                       |
| Methane (CH4)        | < 1.5                  | 0.8 - 1.8                       |
| LPG                  | < 2000                 | 0.1 - 1.0                       |
| Temperature          | 20 - 25°C              | 25 - 35°C                       |
| Humidity             | 30% - 60%              | 40% - 70%                       |

This data is critical for monitoring air quality, especially in cities like **Lahore**, where pollution levels can exceed safe thresholds.

## Web Server Interface

The project features a user-friendly web interface that displays real-time sensor data. Users can access this interface via a Wi-Fi connection to view gas levels, temperature, and humidity. Below is a preview of the interface:

![image](https://github.com/user-attachments/assets/d3c1b169-74f1-4c93-89a4-52b382cba10b)


## Conclusion

The **Carbon Footprint and Air Quality Monitor** demonstrates how affordable technology can be utilized to monitor air quality and contribute to climate change awareness. While the sensors need calibration for accurate data, this project offers a valuable starting point for real-time environmental monitoring. Future enhancements, including calibration, improved power sources, and data storage, could make this device a powerful tool for research and long-term environmental monitoring.

