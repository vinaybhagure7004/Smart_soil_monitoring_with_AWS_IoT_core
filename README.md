# Smart_soil_monitoring_with_AWS_IoT_core

## Overview
This project monitors plant health using an ESP32-C6 microcontroller, a DHT22 sensor (temperature & humidity), and a soil moisture sensor. 
Data is sent securely to AWS IoT Core for cloud integration and visualization. 
Later, a TinyML model will run on the ESP32 to predict plant stress locally using TensorFlow Lite or Edge Impulse.


### Features
- Real-time sensor data collection (temperature, humidity, soil moisture)
- Secure MQTT communication with AWS IoT Core
- Cloud storage and visualization using AWS services (Timestream, QuickSight)
- Alerts via AWS Lambda (e.g., low soil moisture)
- Edge AI (TinyML) for on-device plant stress prediction (future upgrade)


## Architecture
images/architecture.png  ((Add an image later when ready))

## Hardware
- ESP32-C6
- DHT22 sensor
- Soil moisture sensor
- Jumper wires
- Breadboard

## Software
- Arduino IDE
- AWS IoT Core
- AWS Lambda
- AWS Timestream / DynamoDB
- AWS QuickSight or Grafana
- Python (for data preprocessing and ML model training)



## Setup
1. Provision device in AWS IoT Core and download certificates.
2. Configure Arduino IDE with ESP32 board support.
3. Upload certificates to ESP32 (SPIFFS or embed in code).
4. Flash ESP32 with the provided firmware.
5. Create IoT Rule to route data to Timestream/DynamoDB.
6. Set up QuickSight dashboard for visualization.

## Usage
- Power on ESP32 and connect to Wi-Fi.
- Sensor data will be published to AWS IoT Core every 10 seconds.
- View real-time data in QuickSight dashboard.
- 



## Future Enhancements
- Deploy TinyML model on ESP32 for local inference.
- Add motor control for automated irrigation.
- Integrate Node-RED for local dashboard and hybrid control.
