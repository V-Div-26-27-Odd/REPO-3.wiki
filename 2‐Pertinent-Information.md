# **Automatic Waste Sorting Machine (wet/dry and metal/non-metal)**

## `What our machine does?`

* Our machine is a conveyor-based prototype that automatically sorts waste into three bins (wet, metal and non-metal), assisting manual sorting.
* A 12 V DC geared motor (about 60 rpm), driven through an L298N motor driver, moves a rubber belt that carries items from the input hopper to the two sensor stations.
* An IR obstacle sensor (FC-51) at the hopper exit detects each item and tells the ESP32 to start tracking it.
* An HL-69 moisture sensor (read through its LM393 comparator module) measures the item’s surface conductivity and reports it as wet or dry.
* Wet items are removed first. An MG996R servo (6 V) drives a slider-crank pusher with a 100 mm stroke that slides the item off the belt into the green box fixed to the frame side. Removing them first keeps wet waste from dirtying the belt and sensing tray, and from giving false readings at the metal stage.
* Dry items continue to the end of the belt and drop into the sensing chamber. An LJ18A3-8-Z/BX inductive proximity sensor (M18, 8 mm range, 12 V, NPN output) under the tray detects whether the item is metal.
* A second MG996R servo tilts the tray by 30°, so metal slides into the metal box on one side and non-metal into the non-metal box on the other.
* An ESP32 DevKit (3.3 V logic) reads all three sensors and controls the pusher servo, the tray servo and the belt motor using the programmed sequence. An optocoupler (or voltage divider) protects its input from the sensor’s 12 V output.
* A 12 V, 5 A DC adaptor powers the machine, with a 12 V to 6 V buck converter (XL4015, 5 A) for the two servos. An emergency stop switch (a normally-closed push button) in the 12 V line cuts power to everything in case of a jam or hazard.

## `Why we're building it?`
* Sorting mixed waste by hand is slow, repetitive and unpleasant. At places like fruit vendors, small farms and supermarkets, the person doing it also has to handle wet, dirty items.
* We are building a low-cost conveyor machine that sorts items into wet, metal and non-metal bins automatically, so the person only has to load the hopper and empty the bins.
* It is aimed at small operators, so every part is chosen to be cheap and easy to replace. It uses an ESP32 DevKit controller, an HL-69 moisture sensor, an LJ18A3-8-Z/BX inductive sensor, an FC-51 IR sensor and two MG996R servos, and the cost target is to stay under ₹8,000.
* The frame is aluminum which keeps the machine light and easy to build in Thinkering Lab 1.
* Wet waste is common at fruit vendors and farms, and metal (cans, foil) is more common at supermarkets. Doing both stages in one machine lets it serve all three.
* The ESP32 firmware is written as a simple state machine, so new sorting categories (for example plastic or paper using a camera) can be added later without rebuilding the hardware.


## `Existing similar projects (reference prototypes)`
---------------------------------------------------------------------------------------------------------------------------------------------------------

### **1. Metal and Non-metal segregating machine** 

 
<img width="1222" height="772" alt="image" src="https://github.com/user-attachments/assets/a1b1d9fd-c5e8-4994-b62d-a234c27f9076" />

* Controller: a Delta PLC, which typically runs on 24 V DC.
* Sensors: two threaded inductive proximity sensors (typically M12 to M18, 4 to 8 mm range, 10 to 30 V DC) are mounted above the belt, and one shows a red LED indicator.
* Rack and Pinion mechanism: two small brushed DC gear motors (typically 12 V or 24 V, about 0.2 to 0.5 A no load) turn plastic pinions that slide plastic racks across the belt and push items off the side into the bins.
* Belt and controls: a black rubber belt driven by a third DC gear motor, small limit switches beside the racks, and green and red illuminated push buttons at the front.
* Limitations : it sorts only metal and non-metal (no moisture stage), plastic gears can strip in a jam, and the PLC makes it costly and bulky compared to ESP32.
* Reference : https://youtu.be/YkioYSAUydg?si=-AKmTG72T5blhiXY

### 2. Servo-arm colour-sorting machine

<img width="443" height="602" alt="image" src="https://github.com/user-attachments/assets/c045c419-56e4-486a-8e7f-d98b10eb02d0" />


* It is a sorter made from laser-cut plywood with finger joints. Three colour-matched bins (green, blue, red) sit around a black belt. Coloured cubes land in the bin of their own colour.
* It sorts by colour, not by material. A TCS3200 colour sensor module is mounted over the start of the belt which decides which bin the cube goes to.
* It is a simple example of a swing-arm pusher mechanism.
* A yellow DC gear motor (3 to 6 V, 0.15 to 0.25 A ) at the far end turns the belt roller.
* A blue micro servo (SG90-type: 4.8 to 6 V, about 1.8 kg·cm, about 0.65 A if stalled) swings a long white arm across the belt. The arm sweeps the cube sideways into the red bin. Only one arm is visible, so I can’t tell how the green and blue bins are served.
* Limitations : it only separates colours, works only with light cubes, runs on batteries, and uses a small plastic servo arm. 
* Reference : https://www.youtube.com/shorts/HdYP6mvLWew

### `3.Servo-diverter wet / dry waste sorter (cardboard prototype)`
<img width="1118" height="1407" alt="image" src="https://github.com/user-attachments/assets/a48090df-25ca-47f4-af53-16e2300890b6" />


* It is a cardboard prototype with a green WET WASTE bin and a blue DRY WASTE bin. The sample item in the photo is a crumpled paper ball, which counts as dry.
* Item detection: HC-SR04-type ultrasonic sensor ( 5 V, draws about 15 mA and has a 2 to 400 cm range). 
* Wet/dry sensing: HL-69 moisture sensor (0 to 4 V)
* Actuator: a blue micro servo with a white horn (SG90-type: 4.8 to 6 V, about 0.65 A ) sits on the right side. It swings the cardboard funnel and chute so the item slides by gravity into the right bin, which is a diverter-gate.
* Controller and wiring: jumper wires run off to the left side. Arduino-Uno board is used.
* Limitations : one item at a time, no conveyor, a cardboard frame, only two categories and no metal stage. 
* Reference : https://www.youtube.com/shorts/rscxGMS2caM


