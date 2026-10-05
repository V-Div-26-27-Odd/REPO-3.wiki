## PUGH CHART
## Assign Weights to the Objectives

| Objectives | Weights |
| :--- | :---: |
| Automatic Segregation| 8 |
| Easily Recyclable | 7 |
| Portability | 8 |
| Efficiency | 7 |
| Cost | 8 |
---

## Pugh Chart for Alternative Designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |Design 5|
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Automatic Segregation | 8 | Datum | + | 0 | - | + |
| Easily Recyclable | 7 | Datum | - | 0 | - | + |
| Portability | 8 | Datum | + | - | - | - |
| Efficiency | 7 |  Datum | - | - | - |0 |
| Cost |8| Datum | +| -  | - | - |
| **Score (+)** | | 0| 22| 0 | 0 | 13 |
| **Score (-)** | | 0| 14 | 23 | 36 | 16 |
| **Total** | | **0** | **8** | **-23** | **-36** | **-3** |

---

## 5.1 JUSTIFICATIONS FOR SCORE GIVEN 
| Design No. | Objective | Score Allocated | Justification for the Score |
| :---: | :--- | :---: | :--- |
| **1** | Automatic Segregation| 8 |It uses sensors and different type of mechancial mechanisms to identify and seperate different type of wastes. |
| | Easily Recyclable | 7 | The proper segregation makes the collected materials easier to process and send for recycling, reducing the amount of mixed waste that goes to landfills. |
| | Efficiency| 7 | It provides continuous movement of waste through each sorting stage which makes it efficient. it also maintains steady flow of waste and sorts quickly and systematically. |
| | Cost |8| The capacitive and inductive sensors and the small side-pusher servos are all inexpensive, off-the-shelf parts, keeping overall build cost low despite having two sorting stations. |
| **2** | Automatic Segregation| 6 | The operator manually touches each item to the moisture pad strip and sweeps it with the metal coil wand, giving some direct exposure to wet or sharp waste. |
| | Easily Recyclable | 7 | It seperates waste into different categories such as wet,dry,metal and non metal which makes the collected materials easy to identify and recycle |
| | Portability| 9| The whole bench is just a desk with a moisture pad strip, coil wand, and drop holes — no motors or conveyor — so it is light and easy to relocate. |
| | Efficiency| 5 | It provides a systematic and organized way to inspect and identify waste and reduces inspection time.|
| | Cost | 9 | Very low cost since the design avoids motors, conveyors, and servo actuators entirely — just a wand, a pad strip, and indicator LEDs. |
| **3** | Automatic Segregation| 7 | The vibration and eccentric-weight motors sit beneath the chute, and the two trapdoors are the only moving parts near the item stream, keeping exposure fairly low, and this is how it segregates. |
| | Easily Recyclable | 7 | Items are placed on the vibrating chute and automatically routed by Trapdoor 1 (moisture) and Trapdoor 2 (metal) as they travel, reduces mixing and contamination of recyclable waste which simplifies recycling. |
| | Portability| 7| Skipping a full conveyor belt in favour of a vibrating chute keeps the structure lighter, though the vibration motor and eccentric weight still add some bulk. |
| | Efficiency| 6 | Uses standard servo-driven trapdoors, but the eccentric-weight vibration mechanism itself is a more custom which helps in efficiency. |
| | Cost | 7 | Cheaper than a full conveyor system since it only needs a vibration motor and two trapdoor servos, though the eccentric-weight assembly adds some cost. |
| **4** | Automatic Segregation| 5 | It segregates waste based on size through the rotating drum which allows the smaller particles to pass through the perforations while larger waste continues forward. |
| | Easily Recyclable | 6| It separates waste into different categories using a rotating cylindrical screen with different sized openings. |
| | Portability| 4| The drum, its support rollers, and driven frame make this the bulkiest and least portable design of the five. |
| | Efficiency| 6 |Uses standard servo-driven trapdoors, but the eccentric-weight vibration mechanism itself is a more custom which helps in efficiency. |
| | Cost | 5 | Higher cost due to the drum shell, driven support rollers, and the motor needed to rotate the whole assembly. |
| **5** | Automatic Segregation| 7 | Items fall by gravity through an enclosed vertical tower, so apart from the two servo flaps there are few exposed moving parts near the operator, which helps in automatic segregation. |
| | Easily Recyclable | 6| It separates waste into different categories such as wet, dry, metal and non-metal which makes the collected materials easy to identify and recycle. |
| | Portability| 5| The tall vertical stack keeps the floor footprint small, but its height makes the unit awkward to move or fit into a low space. |
| | Efficiency| 7| Uses standard moisture sensor pins, an inductive metal sensor, and two servo flaps — all well-documented, easy-to-source components, which makes it efficient. |
| | Cost | 6 | Avoiding a conveyor motor keeps cost down, but two sensor stages and two servo flaps stacked vertically still add up to a moderate build cost. |
---


## 5.2 SELECTED DESIGN

<img width="688" height="551" alt="ghgh" src="https://github.com/user-attachments/assets/879245ac-b0ae-48e3-b8a2-52524274613f" />


MECHANISMS
* Components are fed from hopper using DC geared motor
* Sensor detects each component and sends signal
* Camera identifies the component type
* Rotating disc rotates and position the object at correct place using stepper motor
* Components falls into respective bin using servo flap


## 5.3 PRODUCT ARCHITECTURE

## FUNCTION CLUSTERING
<img width="500" height="500" alt="Screenshot 2026-10-05 002733" src="https://github.com/user-attachments/assets/a7f825e1-9647-4189-bcd0-bdad3e3bf62e" />


## Subsystem List

| SL.# No. | Subsystem |
| :---: | :--- |
| 1 | Handling unit |
| 2 | Sensing and computing unit |
| 3 | Sorting unit |
| 4 | Storage unit |

---

## 5.4 INTERACTION BETWEEN SUBSYSTEMS

### Subsystem 1: Handling Unit
| Interaction Type | Subsystem 2 (Sensing & Computing) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | yes | - | Components moves to sensing unit |
| **Data** | - | - | |
| **Material** | yes | - | Metals/semiconductor interacts with sensors |

### Subsystem 2: Sensing and Computing Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | - | |
| **Data** | yes | yes | Sensing unit sends signal to control handling |
| **Material** | - | yes | Sensing unit sends component category to sorting |

### Subsystem 3: Sorting Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 2 (Sensing & Computing) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | - | No direct contact between sorting and handling units |
| **Data** | - | - | No direct reverse interaction is required |
| **Material** | - | - | |

### Subsystem 4: Storage Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 2 (Sensing & Computing) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :---: | :--- |
| **Spatial** | - | - | yes | Positioned directly beneath or adjacent to sorting flaps/chutes |
| **Data** | - | - | - | No direct reverse data signal required |
| **Material** | - | - | yes | Receives and holds segregated components from the sorting unit |

