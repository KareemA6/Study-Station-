# Study Station

## Project concept

My project monitors my study environment by measuring light, temperature, humidity and distance. It uses an Arduino UNO and a Node-RED dashboard.

## Target tier

Tier 2

## Components

- Arduino UNO
- Breadboard
- LDR light sensor
- DHT11 sensor
- HC-SR04 distance sensor
- IR receiver and remote
- RGB LED
- Resistors and jumper wires

## How it works

The Arduino reads the sensors every 2 seconds and sends the data to Node-RED at 9600 baud.

The RGB LED changes colour depending on the distance:

- Red: Too close
- Green: Normal distance
- Blue: Far away

The distance threshold can be changed using the dashboard slider. The LED alerts can also be turned on or off using the dashboard or remote.

## Dashboard

The dashboard has two pages.

### Study Station

- Live sensor readings
- Raw and converted light values
- Temperature and distance charts
- LED switch
- Distance threshold slider
- Custom header and clock

### Statistics

- Minimum and maximum distance with timestamps
- Average and moving average
- Number of measurements
- Threshold crossings
- Time above and below the threshold
- Distance trend
- Reset button

Invalid measurements and unsupported serial commands are filtered out.

## How to run

1. Connect the Arduino and sensors.
2. Install the required Arduino libraries (DHT, Adafruit Unified Sensor and IRremote).
3. Upload the combined Arduino code.
4. Start Node-RED.
5. Install the serial port and Dashboard 2.0 packages.
6. Import the JSON dashboard file.
7. Select the correct COM port and deploy.
8. Open http://localhost:1880/dashboard.

## Problems and reflection

I had some problems with wiring, incorrect sensor readings and the COM port. Testing the components separately helped me find and fix these problems.

During this project, I learned how sensors work, how Arduino communicates with Node-RED and how sensor data can be displayed on a dashboard.

The light percentage is relative, and the distance sensor can sometimes detect nearby objects.

In the future, I could add an LCD screen and a study timer.
