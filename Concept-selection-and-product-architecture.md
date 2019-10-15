Below are the identifed and prioritized objectives.
1.  Cost effective
1. Automatic-The machine must sense the presence of cups.
1. Should be safe to use-Safety gaurds must be provided
1. Should be Rugged.
1. .Portable-Must be easily lifted and shifted to any other places if necessary

### Assign weightage for the stated objectives.

|Objectives|Weightages|
|---|---|
|Automatic|4|
|Cost effective|5|
|Portable|1|
|Safety|3|
|Rugged|2|

## PUGH CHART

|Objectives|Design 1|Design 2|Design 3|Design 4|
|---|---|---|---|---|
|Cost effective|-|D|+|+|
|Automatic|+|D|+|+|
|Safety|+|D|+|-|
|Rugged|+|D|+|+|
|Portable|-|D|+|+|
|+Score|3|0|5|4|
|-Score|2|0|0|1|
|Total|1|0|5|3|


# Justifications:

|Design idea no.| Objective|Score given|Justification|
|---|---|---|---|
|01|Cost effective|-|as the structure of the working model is quiet bulk it may affect or alter the users expectation for machines cost.
||Automatic|+|the crushing of the cups in the machine can be controlled using sensors; and the machine can crush cups both horizontal moving piston and through rollers.
||Safety|+| the machine has well built safety measures in consideration to the placing ,crushing and dispensing of the cups.
||Rugged|+|the machine is built in such a way that it can withstand rough usage,wearing and tearing procedures and has a long duration of working.
||Portable|-|as the machine is heavy it is quite difficult for it's movement on the daily basis.

|Design idea no.| Objective|Score given|Justification|
|---|---|---|---|
|03 |Cost effective|+ |Because it has a piston which crushes as well as  dispenses the cups;a separate dispenser is not required.
||Automatic|+ | The sensor senses the presence of the cups in the crushing slot and initiates the process of crushing and dispensing with the piston. There is no need of a separate device to place the cups into the crushing slot as the cups automatically roll down through the cup holder into the crushing slot due to gravitational force.
||Safety|+ |The cups automatically roll down into the crushing slot due to gravitational force. There is no need of manually placing the cups in front of the piston.
||Rugged|+ |It is strongly made and capable of withstanding rough handling.
||Portable|+ |It can be easily carried or moved from one place to another. It can even be disassembled and reassembled when necessary.

|Design idea no.| Objective|Score given|Justification|
|---|---|---|---|
|04|Cost effective|+|this present model is affordable according to the user requirements; the overall construction of the model is based on the commonly used principles.
||Automatic|+|the shown model can work on the of sensors to sense the number of cups crushed and in the automatic detection of the presence of cup.
||Safety|-|the presented model has quite violated the simple rules of safety such as the method of placing the cups.
||Rugged|+|the machine is capable at the time of heavy usage and through rough methods as it uses vertically moving piston for crushing of cups and horizontally moving piston for dispensing of crushed cups.
||Portable|+|the model can be easily transported from one position to other as the easily moving ball bearing are used in place of wheels.

## Selected Design

****According to the pugh chart the model that has been selected is DESIGN NO.03****

![](https://github.com/f-division-2019-2020-odd/Repo-08/blob/master/IMG-20191014-WA0000.jpg?raw=true)

### Clustering of sub-function and functions in to sub system in glass box/function tree.
![](https://github.com/f-division-2019-2020-odd/Repo-08/blob/master/002.jpg?raw=true)

## Identified list of subsystem
|Sl. no|Sub system|
|--|--|
|1|Crushing and dispensing of cups|
|2|Count of cups|

# System interaction details table(for all subsystems)
Interaction details

Material interactions: Solids, there is no change in the state from one subsystem to other.

Energy interactions: Electric energy, in the process of crushing of cups electrical energy is converted to mechanical energy. Rotational motion of the motor is converted into transnational motion in the piston.

Data interactions: Signals ( displaying the number of cups crushed, alerting the user , crushing and dispensing of cups) that must be processed from one subsystem to the next.

Spatial interactions:  Geometrical dimensions, proper working of the model, tolerance to harsh conditions that must be maintained between the subsystems.

### Crushing and dispensing of cups
|Interaction|Crushing and dispensing of cups|Count of cups|
|---|---|---|
Energy interaction|Yes|No|
Data interaction|No|Yes|
Material interaction|Yes|Yes|
Spatial interaction|No|No| 

The piston of the machine  crushes the cups and even dispenses the cups right after the crushing process as the cups are even moved towards the outlet during the process of crushing itself. Hence the piston acts as the crusher as well as the dispenser.

### Count of cups
|Interaction|Count of cups|Crushing and dispensing of cups|
|---|---|---|
Energy interaction|No|Yes|
Data interaction|Yes|No|
Material interaction|Yes|Yes|
Spatial interaction|No|No| 

As the crushed cups are being dispensed into the trash can, the sensor at the opening of the of the trash can senses the cups and displays the count of cups on the display screen.
 



### Component Hierarchy 
(list of materials using and cost offered for them.) 

|Sl.no|Materials|Cost(in rupees)|
|---|---|---|
|1|DC motor|155|
|2|IR sensor|50|
|3|LCD Display|130|
|4|Piston made of plastic|100|
|5|Arduino mega|900|
|7|Plastic rods|100|
|8|Wheel made of plastic|100|
|9|Foam board|500|
||Total|2135|


### Geometrical Layout
![](https://github.com/f-division-2019-2020-odd/Repo-08/blob/master/IMG-20191014-WA0001.jpg?raw=true)


### Billing of materials

|Sl.no|Materials|Cost(in rupees)|
|---|---|---|
|1|DC motor|155|
|2|IR sensor|50|
|3|LCD Display|130|
|4|Piston made of plastic|100|
|5|Arduino mega|900|
|7|plastic rods|100|
|8|Wheel made of plastic|100|
|9|Foam board|500|
||Total|2135|