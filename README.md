# AI Night-Time Activity Monitor for Supported Living

An IoT system that helps lone night staff in supported living know when a resident may need help, without cameras and without collecting names.

## The problem
In supported living, residents live independently but a single member of staff often covers the night shift. Staff can't check every room, and CCTV is only allowed in communal areas. Residents need privacy and dignity, but staff need to know if someone gets up and doesn't return safely.

## The solution
- Sensors in the room (motion, distance, temperature, humidity and light) connected to an **Arduino Uno WiFi Rev2**
- Data sent securely over **MQTT with TLS** to an **Adafruit IO** dashboard every 20 seconds
- A **two-stage alert**: the resident can cancel with an "I'm OK" button; if they don't, staff are alerted and acknowledge it on the dashboard
- **Privacy by design**: no cameras, no names, and no screen light that could disturb sleep

## Machine learning
- Collected my own dataset: 724 labelled readings across 4 activity classes
- Used 10-second windows and a chronological 70/30 train-test split
- Compared four models:

| Model | Accuracy |
|---|---|
| Decision tree (depth 3) | **84%** (macro F1 0.836) |
| Random forest | 82% |
| SVM | 78% |
| kNN | 74% |

- Found that the light sensor was misleading, because it tracked *when* data was recorded rather than real activity, so I removed it
- Exported the decision tree to Arduino C so it can run on the device itself

## What I learnt
- Real-world testing found limitations, such as slippers near the sensor causing false alerts, and the rule not telling the difference between getting up and returning to bed
- Future work: a more accurate humidity sensor (DHT22) and a low-brightness display

## Tech
Arduino · C++ · Python · scikit-learn · MQTT (TLS) · Adafruit IO

*Built for the Principles and Design of IoT Systems module, MSc IoT with Data Science, University of Salford (2026).*

## Dataset
`night_care_data.csv` – 724 labelled sensor readings I collected myself (181 per activity), recorded about once per second.

| Column | Meaning |
|---|---|
| `ms` | Time since the Arduino started (milliseconds) |
| `motion` | PIR motion sensor (1 = movement detected) |
| `distance` | Ultrasonic distance in cm (0 = no echo, filtered out in analysis) |
| `light` | Light level from the LDR (raw reading) |
| `temp` | Temperature in °C (DHT11) |
| `humidity` | Humidity from the DHT11 – stays at 5.0 because the sensor read below its working range, so it was excluded |
| `state` | Alert state from the system's rule-based logic |
| `label` | Activity: `in_bed`, `getting_up`, `walking`, `still_after_exit` |

No cameras, names or personal information were collected.
