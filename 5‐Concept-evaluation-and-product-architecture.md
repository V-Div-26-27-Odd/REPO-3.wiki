# PUGH CHART
## *Assign Weights to the Objectives*

| Objectives | Weights |
| :---: | --- |
| Automatic Segregation| 8 |
| Easily Recyclable | 7 |
| Portability | 8 |
| Efficiency | 7 |
| Cost | 8 |
---

## *Pugh Chart for Alternative Designs*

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

## *5.1 JUSTIFICATIONS FOR SCORE GIVEN*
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


## *5.2 SELECTED DESIGN*

<img width="688" height="551" alt="ghgh" src="https://github.com/user-attachments/assets/879245ac-b0ae-48e3-b8a2-52524274613f" />


MECHANISMS
* Items are fed from the infeed hopper onto the conveyor belt, which carries them one by one toward the sensor stations.
* The capacitive moisture sensor, mounted on a gantry over the belt, checks each item and sends a wet or dry signal to the microcontroller.
* If the item is wet, the microcontroller activates the servo motor, and the side pusher shoves the item off the belt into the wet bin.
* Dry items continue along the belt to the second gantry, where the inductive sensor detects whether the item is metal.
* If the item is metal, a second servo-driven side pusher moves it off the belt into the metal bin.
* Items that are dry and non-metal are swept off by the non-metal scraper at the end of the belt and sent to the final item drop.
* The final item drop guide directs these non-metal items into the last bin, so every item ends up in one of three bins: wet, metal or non-metal.


## *5.3 PRODUCT ARCHITECTURE*

### FUNCTION CLUSTERING

<img width="888" height="525" alt="image" src="https://github.com/user-attachments/assets/9987a437-ba90-4d06-92d9-5f2ddb15d288" />

### Subsystem List

| SL.# No. | Subsystem |
| :---: | :--- |
| 1 | Handling and Sorting Unit |
| 2 | Sensing and Control Unit |
| 3 | Storage Unit |

---

## *5.4 INTERACTION BETWEEN SUBSYSTEMS*

### Subsystem 1: Handling and Sorting Unit
| Interaction Type | Subsystem 2 (Sensing & Control) | Subsystem 3 (Storage) | Interaction Details|
| :--- | :---: | :---: | :--- |
| **Spatial** | yes | - | The wastes need to be sensed and segregated and then collected in individual baskets, for appropriate collection, spacing needs to be considered. |
| **Data** | - | - | No data transferred |
| **Material** | -| yes | material or type of material to be considered while collecting separately after sensing |


### Subsystem 2: Sensing and Control Unit
| Interaction Type | Subsystem 1 (Sensing & Control) | Subsystem 3 (Storage) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | yes| According to sorted wastes ,they have to collected separately.|
| **Data** | - | yes | The sorted wastes types to be considered while collecting. |
| **Material** | - | yes | Material or type of the waste effects collection unit based on sorting unit. |

### Subsystem 3: Storage Unit
| Interaction Type | Subsystem 1 (Sensing & Control) | Subsystem 2 (Sensing & Control) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | -yes| Ample space is required from handling unit to sense or detect wastes properly. |
| **Data** | yes| - | Data is transferred from sensing or detecting unit for the wastes to be sorted. |
| **Material** | yes | - | Material or type of wastes from sense or detecting unit will affect the sorting process. |

