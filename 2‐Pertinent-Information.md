# **Automatic Waste Sorting Machine (wet/dry and metal/non-metal)**

## **What our machine does?**

* Our machine is a conveyor-based prototype that automatically sorts waste into three bins (wet, metal and non-metal), assisting manual sorting.
* A 12 V DC geared motor (about 60 rpm), driven through an L298N motor driver, moves a rubber belt that carries items from the input hopper to the two sensor stations.
* An IR obstacle sensor (FC-51) at the hopper exit detects each item and tells the ESP32 to start tracking it.
* An HL-69 moisture sensor (read through its LM393 comparator module) measures the item’s surface conductivity and reports it as wet or dry.
* Wet items are removed first. An MG996R servo (6 V) drives a slider-crank pusher with a 100 mm stroke that slides the item off the belt into the green box fixed to the frame side. Removing them first keeps wet waste from dirtying the belt and sensing tray, and from giving false readings at the metal stage.
* Dry items continue to the end of the belt and drop into the sensing chamber. An LJ18A3-8-Z/BX inductive proximity sensor (M18, 8 mm range, 12 V, NPN output) under the tray detects whether the item is metal.
* A second MG996R servo tilts the tray by 30°, so metal slides into the metal box on one side and non-metal into the non-metal box on the other.
* An ESP32 DevKit (3.3 V logic) reads all three sensors and controls the pusher servo, the tray servo and the belt motor using the programmed sequence. An optocoupler (or voltage divider) protects its input from the sensor’s 12 V output.
* A 12 V, 5 A DC adaptor powers the machine, with a 12 V to 6 V buck converter (XL4015, 5 A) for the two servos. An emergency stop switch (a normally-closed push button) in the 12 V line cuts power to everything in case of a jam or hazard.

## **Why we're building it?**
* Sorting mixed waste by hand is slow, repetitive and unpleasant. At places like fruit vendors, small farms and supermarkets, the person doing it also has to handle wet, dirty items.
* We are building a low-cost conveyor machine that sorts items into wet, metal and non-metal bins automatically, so the person only has to load the hopper and empty the bins.
* It is aimed at small operators, so every part is chosen to be cheap and easy to replace. It uses an ESP32 DevKit controller, an HL-69 moisture sensor, an LJ18A3-8-Z/BX inductive sensor, an FC-51 IR sensor and two MG996R servos, and the cost target is to stay under ₹8,000.
* The frame is aluminum which keeps the machine light and easy to build in Thinkering Lab 1.
* Wet waste is common at fruit vendors and farms, and metal (cans, foil) is more common at supermarkets. Doing both stages in one machine lets it serve all three.
* The ESP32 firmware is written as a simple state machine, so new sorting categories (for example plastic or paper using a camera) can be added later without rebuilding the hardware.


## Existing similar projects (reference prototypes)
---------------------------------------------------------------------------------------------------------------------------------------------------------
### **1. Arduino-based dry, wet and metal waste segregator**
<img width="300" height="300" alt="1st model" src="https://github.com/user-attachments/assets/1c4f8a74-82c1-4ead-bd15-46fa68ebbfde" />


* It is powered by an Arduino and separates dry, wet and metallic waste into dedicated bins. 
* Wet waste is sensed with a rain-sensing module, and metal with an NPN proximity sensor. 
* An IR sensor module detects the item, and a stepper motor with a driver plus a micro servo do the moving.
* The proximity sensor is wired to the battery rather than the Uno, because the stepper motor draws more power than the board can supply. 
* It runs on a lithium-ion battery in a battery case, and the frame is made from board sheet and a plastic bottle. 


### **2. Automatic waste sorting machine (three-category sorter)**

<img width="300" height="300" alt="DIY Waste Sorting Machine Infographic" src="https://github.com/user-attachments/assets/16f8c424-2bee-400c-afa8-4f10882df628" />

* The team built it to sort at least two waste types, and it ended up sorting three. 
* The metal sensor is an LJ30A3-15-Z/AX inductive proximity switch with a 15 mm detecting distance and an M30 thread. 
* It is a DC 3-wire, NPN normally-closed device with a 6-36 V supply and 300 mA output.
* A capacitive sensor is added because it can sense any object within its range, not just metal. 
* Both the gate and the pipe are driven by TowerPro MG996R metal-gear servos, and the structure uses 4 mm plywood with a 125 mm UPVC pipe and elbow.

### **3. Metal and Non-metal segregating machine** 

 
<img width="1222" height="772" alt="image" src="https://github.com/user-attachments/assets/a1b1d9fd-c5e8-4994-b62d-a234c27f9076" />

* Controller: a Delta PLC (the box in the photo looks like a compact DVP-series unit), which typically runs on 24 V DC.
* Sensors: two threaded inductive proximity sensors (typically M12 to M18, 4 to 8 mm range, 10 to 30 V DC) are mounted above the belt, and one shows a red LED indicator.
* Rack and Pinion mechanism: two small brushed DC gear motors (typically 12 V or 24 V, about 0.2 to 0.5 A no load) turn plastic pinions that slide plastic racks across the belt and push items off the side into the bins.
* Belt and controls: a black rubber belt driven by a third DC gear motor, small limit switches beside the racks, and green and red illuminated push buttons at the front.
* Limitations (our assessment): it sorts only metal and non-metal (no moisture stage), plastic gears can strip in a jam, and the PLC makes it costly and bulky compared with our ESP32 design.
* Link : https://youtu.be/YkioYSAUydg?si=-AKmTG72T5blhiXY
