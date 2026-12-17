# Ultrasonic proximity indicator

**Arduino Uno · HC-SR04 · LED · Piezo buzzer**

Move a flat object toward the sensor. At a calculated distance of **125 cm or less**, the LED lights up and the buzzer sounds. Move the object away and both outputs switch off.

[Watch the prototype](https://user-images.githubusercontent.com/90192366/225454441-dff82d21-24fa-4bef-abcd-c132847b1577.mp4) · [Read the sketch](code.cpp)

![Arduino Uno breadboard layout with ultrasonic sensor, LED and buzzer](https://user-images.githubusercontent.com/90192366/225453772-f2bc4265-647c-4dd5-9eed-ba8605661f4c.png)

## Wiring and upload

Use a breadboard, jumper wires, an LED with a series resistor and a passive piezo buzzer. Disconnect power before wiring. Connect the sensor to the Uno's 5 V and GND and use a common ground for the outputs.

| Uno pin | Component | Direction at the Uno |
| --- | --- | --- |
| D2 | HC-SR04 TRIG | Output |
| D3 | HC-SR04 ECHO | Input |
| D4 | LED through a current-limiting resistor | Output |
| D5 | Piezo buzzer | Output |

Create a new Arduino IDE sketch, replace its contents with [code.cpp](code.cpp), select the Uno and its serial port, and upload. The program initializes serial at 9600 baud but does not print readings.

## From echo to alert

1. The sketch drives TRIG high for 5 microseconds and measures the HIGH pulse on ECHO using `pulseIn`.
2. It divides the duration in microseconds by 29, then by 2 to account for the round trip. Integer arithmetic discards the fractional part before assignment to the distance variable.
3. A reading at or below the threshold turns on D4 and requests a 100 Hz tone for 125 ms. Each qualifying loop can retrigger the tone.

## Bench checks

| Test | Expected behavior |
| --- | --- |
| Flat target about 80 cm away | LED on and tone active |
| Flat target about 160 cm away | LED off and tone stopped |
| No echo before timeout | A zero reading triggers the alert |

To change the threshold, edit `distance <= 125` in the loop. If the alarm stays on, check the TRIG and ECHO connections and inspect the raw duration before adjusting the threshold.

**Prototype limitation** — A missing echo looks like a nearby object. This is a bench demonstration. Do not rely on it for vehicle safety.

Adapted by charon from an Arduino ultrasonic sensor example.
