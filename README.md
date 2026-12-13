# BYTE – Smart Studystation

## Concept

Whenever I study, I often lose track of time and keep taking breaks, I easily get distracted by the notifications I get on my phone and start scrolling through social media. This gave me the idea of creating BYTE.

BYTE is my study companion that helps me manage my time and monitor my study environment. I can control my study sessions using a remote, check the conditions around my desk and I can play mini games during breaks so that I don't get distracted by my phone.

I wanted to make something interactive that I could actually use in my daily life, and that will help me fix my problems with managing time.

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
- Average distance
- Moving close or further away
- Number of distance warnings
- Time above and below the distance limit
- Time when the minimum and maximum were measured
- Total measurements
- Study time, pauses and best reaction time

These stats help the user see how their distance changes, and how often they get too close and how long they study.

The light sensor gives a value between 0 and 1023, I convert the number to percentage this code :
"Percentage = raw value / 1023 × 100"

This shows the relative light level.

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

I started by testing my components separately then uploading each component code to github. Once they worked I combined them all and started working on my dashboard.

I tried making a game with a joystick but I couldn't get the joystick to start working in the game even tho the codes in Arduino were working perfectly fine. Instead I made 2 small games that I can play during a small break, and hopefully in the future I will be adding more entertaining mini games.

One of my biggest problems was the delay between Arduino and Node-Red. I tried different solutions and found out Node-Red was the problem so I added a function called "serial delay fix" with this code on the start up `setInterval(() => { }, 10);`.

If I were to do this project again, I would start earlier, focus on organizing the wires, and add more components to make the project look neat and more entertaining/interactive.

## Sources & tools

- Arduino IDE and libraries
- Node-RED
- FlowFuse Dashboard
- GitHub
- ChatGPT

I used AI assistance to help me with troubleshooting and code development. I connected the hardware and tested every component to make sure it works perfectly.

## BYTE wiring diagram and setup pictures




## Demo video

[Add video link here]
