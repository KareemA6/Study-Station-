# BYTE – Smart Studystation

## Concept

I made BYTE because I often lose track of time and get distracted while studying.

BYTE helps me keep track of my study time without using my phone. It has a study timer, remote controls, distance warnings and sensors that measure light, temperature and humidity. It also has two games to play during breaks: Reaction Rush and Memory Match.

## Components

- Arduino UNO
- DHT11 sensor
- Ultrasonic sensor
- Light sensor (LDR)
- IR receiver and remote
- RGB LED
- Push button
- Breadboard, resistors and wires

## Tier 2

### Tier 1 checklist

- [x] Creative concept
- [x] At least 2 sensors
- [x] Output reacting to sensor data
- [x] Serial communication
- [x] Data validation
- [x] Live gauges and charts
- [x] At least 2 statistics
- [x] Dashboard warning
- [x] Raw and converted analog values
- [x] Code with functions and comments

### Tier 2 checklist

- [x] At least 3 inputs
- [x] New component (IR remote)
- [x] Two-way communication
- [x] At least 2 dashboard controls
- [x] Adjustable threshold
- [x] Advanced statistics and reset button
- [x] Multiple dashboard pages
- [x] Custom HTML/CSS

## Statistics

- Minimum, maximum and average distance
- Average of the last 10 readings
- Distance trend
- Number of distance warnings
- Time above and below the distance limit
- Time when the minimum and maximum were measured
- Total measurements
- Study time, pauses and best reaction time

These statistics help the user see how their distance changes, how often they get too close and how long they study.

The light sensor gives a value between 0 and 1023. I convert it into a percentage using:

`Percentage = raw value / 1023 × 100`

This shows the relative light level, not lux.

## How to run

**Software:**
- Arduino IDE
- Node.js
- Node-RED

**Arduino libraries:**
- DHT sensor library
- Adafruit Unified Sensor
- IRremote

**Node-RED packages:**
- `@flowfuse/node-red-dashboard`
- `node-red-node-serialport`

### Steps

1. Connect the Arduino and upload the code.
2. Close Serial Monitor.
3. Type `node-red` in the terminal.
4. Open `http://localhost:1880`.
5. Import `flows.json`.
6. Select the correct COM port (COM3 for my setup) and set the baud rate to 9600.
7. Deploy and open `http://localhost:1880/dashboard`.

## Process & reflection

I started by testing my components separately. Once they worked, I combined them and started making my dashboard.

I tried adding a joystick, buzzer, LCD and absence detection, but removed them because they caused problems.

My biggest problem was the delay between Arduino and Node-RED. I tested different solutions and eventually added a timer-based workaround that helped.

Next time, I would plan my project better, organize my wires and spend more time learning the code before adding more features.

The distance sensor cannot detect if someone is actually concentrating. The study timer also resets when leaving or refreshing its page.

## Sources & tools

- Arduino IDE and libraries
- Node-RED
- FlowFuse Dashboard
- GitHub
- ChatGPT

I used ChatGPT a lot for ideas, generating code, fixing errors and writing documentation. I connected the components and tested the project myself.

## Demo video

[Add video link here]
