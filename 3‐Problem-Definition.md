<mark>Need statement:</mark>

# Sorting Machine
A waste collection facility currently separates incoming waste into wet and dry categories, and further sorts the dry waste into metal and non-metal, entirely by hand. Because manual segregation is time-consuming and prone to error as waste volumes increase, the facility wishes to go for automating this sorting process.

## `3.1 QUESTION AND ANSWER`
|SL NO|QUESTION|ANSWER|OBJECTIVE/FUNCTION/CONSTRAINT|
|------------|------------|------------|------------|
|01|What is the purpose of this machine?|It can automatically segregate wet,dry ,metal and non-metal items.| Objective|
|02|How will the segregation happen ?|Items will be segregated based on wet and dry items first,then they will be segrated based on metals and non-metals.| Function|
|03|Why are wet and dry items segregated before metals and non-metals ?|Wet waste's moisture can damage sensitive metal detection sensors or interfere with their readings.|Constraint|
|04|What is the objective behind adding a metal/non-metal stage ?|To further segregate dry materials into recylable metal and non-metal fractions, supporting better waste/ recyclable segregation.| Objective|
|05|What power source can the machine use?|A regulated power supply or battery provides consistent voltage to the sensors, motors, and microcontroller.| Function|
|06|What is the purpose of using sensors instead of manual sorting ?| To achieve faster, more consistent, and less-labour-intensive segregation than manual sorting.|Objective|
|07|Where can this be used in real life?|Fruit vendors,small scale farms,supermarkets|Objective|
|08|How does the machine detect whether an item is wet or dry ?|A moisture sensor reads the surface conductivity/ capacitance of the item and reports a wet or dry status. |Function|
|09|What constraint limits the items this machine can handle?| Items must fall within a defined size and weight range that the conveyor and gates can physically manage.| Constraint|
|10|Why this machine has to be affordable ?| Building cost-effective machine will enable small vendors, small scale farms etc to purchase the machine easily.| Objective|
|11|What decides where each item should finally go?|The microcontroller reads the sensor outputs and triggers the correct gate/actuator based on the programmed logic.| Function|
|12|What affects moisture-sensing accuracy?| Ambient humidity can affect the moisture sensor's readings, limiting precision.| Constraint|
|13|What objective relates to future scalability of the product ?| To design the sorting logic properly so that the machine could further be expanded to other categories.| Objective|
|14|How will you ensure that the project is cost-effective ?|Construct the structural frame using affordable, lightweight materials, will use low-cost microcontroller, sensors,etc.| Objective|
|15|What safety constraint applies to the design?|Electrical wires must be minimized, and moving parts like actuators must be safely enclosed to prevent operator injury| Constraint|
|16|What size constraint applies to the overall machine?|The machine must remain compact enough to fit within the available workspace.|Constraint|
|17|What is the role of an emergency stop switch in the machine ?|To instantly cut off power to all actuators and motors in case of a mechanical jam, item obstruction or hazard.| Function|
|18|What constraint applies to mixed-composition items?|Items that are partly wet or made of mixed materials may be misclassified due to sensor limitations.| Constraint|
|19|What moves items into the sensing zone?| A conveyor belt carries items from the input hopper to the sensor stations.|Function|
|20|Why does sorting speed matter in this project ?|It determines the machine's throughput and tells how practical it is for use.|Objective|


## `3.2 BASIC SURVEY AND REQUIREMENT`
|SL NO| Observation from Surveys |Requirements|
|------|-------|----------|
|01|Weight of Machine| 2-5kg, so it is portable|
|02|Cost|It should be built under Rs8000|
|03|Number of sorting cycles it can withstand| Around 2,000-5000 sorting cycles|
|04|Size of the machine| 50cm*50cm*60cm|
|05|Does the machine offer a user-friendly experience? | The overall operation of the machine is simple|


## `3.3 Identifying Client's Objective`

|SL NO|OBJECTIVE|
|-----|---------| 
|01|automatic segregation|
|02|it should easily recycle waste|
|03|It should be efficient|
|04|It should be cost effective|
|05|It should be portable|

**PROBLEM DEFINITION VERSION 1.1**
A waste collection facility currently sorts incoming waste manually into wet and dry categories, and further separates the dry waste into metal and non-metal items automatically. Because manual sorting is slow and inconsistent as waste volumes grow, the facility wishes to go for automating waste segregation which also makes it easier for recycling the wet waste. The objective is to design a machine that automatically segregates waste first into wet and dry categories, and then classifies the dry fraction into metal and non-metal groups, thereby reducing manual effort and improving sorting accuracy which makes it more efficient than normal manual handling. It is cost effective which makes it affordable to everyone.it is portable.

## `3.4 Identify constraints`

|SL.NO|CONSTRAINTS|
|-----|-----------|
|1| Size of the machine should be around 4feet*3feet*2 feet|
|2| It should be built under Rs.8000|
|3| Machine weight should be designed to handle maximum load of motor and conveyor||
|4| Voltage and the range of components should be within safe limits|


**PROBLEM DEFINITION VERSION 1.2**
A waste collection facility currently sorts incoming waste manually into wet and dry categories, and further separates the dry waste into metal and non-metal items automatically. Because manual sorting is slow and inconsistent as waste volumes grow, the facility wishes to go for automating waste segregation which also makes it easier for recycling the wet waste. The objective is to design a machine that automatically segregates waste first into wet and dry categories, and then classifies the dry fraction into metal and non-metal groups, thereby reducing manual effort and improving sorting accuracy which makes it more efficient than normal manual handling. It is cost effective which makes it affordable to everyone.it is portable.
The machine should be designed within a limited budget, within a compact size and weight range.

## `3.5 Establish Functions`

|SL.NO|Functions|
|-----|---------|
|1|it should detect moisture|
|2|it should have metallic property identification|
|3| it should have automated material routing|
|4|it should have real time iotdata|
|5| capacity and level monitoring|

**PROBLEM DEFINITION VERSION 1.3**
A waste collection facility currently sorts incoming waste manually into wet and dry categories, and further separates the dry waste into metal and non-metal items automatically. Because manual sorting is slow and inconsistent as waste volumes grow, the facility wishes to go for automating waste segregation which also makes it easier for recycling the wet waste. The objective is to design a machine that automatically segregates waste first into wet and dry categories, and then classifies the dry fraction into metal and non-metal groups, thereby reducing manual effort and improving sorting accuracy which makes it more efficient than normal manual handling. It is cost effective which makes it affordable to everyone.it is portable. the  functions of this sorting machine is moisture detection, it also has metallic property identification.other major functions is automated material routing,real time iot data and capacity and level monitoring. The machine should be designed within a limited budget, within a compact size and weight range.


