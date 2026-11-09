# **Automatic Waste Sorting Machine (wet/dry and metal/non-metal)**

## **What our machine does?**

* Our machine automatically separates waste into wet, dry, metal and non-metal items, assisting manual sorting.
* A conveyor belt carries items from the input hopper to the sensor stations. 
* A moisture sensor first reads the item's surface conductivity or capacitance and reports it as wet or dry. 
* Wet items are sent out first, because moisture can damage the metal detection sensor or distort its readings.
* The remaining dry items then pass the metal detector, which splits them into metal and non-metal. 
* The microcontroller reads the sensor outputs and triggers the correct gate or actuator using the programmed logic.
* An emergency stop switch cuts power to all motors and actuators in case of a jam or hazard.


## **Why we're building it?**
* Facilities that sort waste by hand find it slow and error-prone, and the problem gets worse as waste volumes grow.
* We want a faster, more consistent, less labour-intensive alternative.
* The machine is aimed at places like fruit vendors, small-scale farms and supermarkets, so it has to be affordable.
* That is why we use a lightweight, low-cost frame, a cheap microcontroller and basic sensors.
* We are also designing the sorting logic so it can later be expanded to more waste categories, and sorting speed matters because it sets how practical the machine is. Our constraints are a limited item size and weight range, a compact footprint, enclosed wiring and moving parts for safety, and the fact that humidity limits moisture-sensor accuracy and mixed-material items can be misclassified.


Existing products in market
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
