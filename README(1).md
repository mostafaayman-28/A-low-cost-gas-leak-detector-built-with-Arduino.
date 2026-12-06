# 🔥 Arduino Gas Leak Alarm

A low-cost gas leak detector built with Arduino. A gas sensor monitors the air continuously, and when the reading exceeds a set threshold the system raises a **visual and audible alarm** (LED + buzzer). Live readings are streamed to the Serial Monitor for calibration and debugging.

### Demo
[`media/gas_alarm_demo.mp4`](media/gas_alarm_demo.mp4): the sensor is tested with gas from a lighter, and the alarm reacts.

### How it works
```mermaid
flowchart LR
    S["Gas sensor (analog out)"] --> A["Arduino reads A1 (0-1023)"]
    A --> M["Serial Monitor (9600 baud)"]
    A --> C{"Value > 400?"}
    C -->|"Yes"| ON["LED + Buzzer ON"]
    C -->|"No"| OFF["LED + Buzzer OFF"]
```

1. The Arduino reads the sensor with `analogRead(A1)` and prints the value to the Serial Monitor.
2. If the value is above the **threshold (400)**, the LED and the buzzer turn **ON**; otherwise they turn **OFF**.
3. The loop repeats every **500 ms**.

### Components
| Component | Notes |
|---|---|
| Arduino Uno | Main controller |
| Gas sensor module | Analog output |
| LED | With a current-limiting resistor |
| Buzzer | Driven directly from a digital pin |
| Breadboard + jumper wires | |

### Wiring
| Part | Arduino pin |
|---|---|
| Gas sensor (analog out) | `A1` |
| LED | `D2` |
| Buzzer | `D3` |

### Calibration
The alarm sensitivity is set by one line in the code:
```cpp
int threshold = 400;
```
Open the Serial Monitor (9600 baud), note the readings in clean air and near gas, and set the threshold between them. A lower value makes the alarm more sensitive.

### How to run
1. Open [`GAS_Sensor/GAS_Sensor.ino`](GAS_Sensor/GAS_Sensor.ino) in the Arduino IDE.
2. Select your board and port, then click **Upload**.
3. Open **Tools → Serial Monitor** and set the speed to **9600 baud**.

# Possible improvements
- Send the alert remotely over MQTT so a leak can be monitored from anywhere.
- Add hysteresis so the alarm does not flicker around the threshold.
- Show the live value on an LCD.

# What I practiced
Analog input · threshold logic · digital outputs · calibration and debugging with the Serial Monitor

### Author
**Mostafa Ayman Abdou** · [GitHub](https://github.com/mostafaayman-28)
</div>
