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

![](https://github.com/f-division-2019-2020-odd/Repo-08/blob/master/WhatsApp%20Image%202019-09-28%20at%2012.52.36%20PM.jpeg?raw=true)

### Clustering of sub-function and functions in to sub system in glass box/function tree.
![Glass box](https://github.com/f-division-2019-2020-odd/Repo-08/blob/master/FUNCTION4-page0001.jpg)

## Identified list of subsystem
|Sl. no|Sub system|
|--|--|
|1|Sensor|
|2|Notification to the user|
|3|Crushing of cups|


# System interaction details table(for all subsystems)
Interaction details

Material interactions: Solids, there is no change in the state from one subsystem to other.

Energy interactions: Electric energy, in the process of crushing of cups electrical energy is converted to mechanical energy. Rotational motion of the motor is converted into transnational motion in the piston.

Data interactions: Signals ( displaying the number of cups crushed, alerting the user , crushing and dispensing of cups) that must be processed from one subsystem to the next.

Spatial interactions:  Geometrical dimensions, proper working of the model, tolerance to harsh conditions that must be maintained between the subsystems.

### Sensor
Interaction| Notification to the user| Crushing of cups|
|---|---|---|
Energy interaction|yes|yes|
Data interaction|yes|yes|
Material interaction|yes|No|
Spatial interaction|yes|yes|

In the prototype of the given machine electrical energy has been converted to the mechanical energy as in the form of moving piston through which cups can be crushed a minimum of 2-3 staked cups can be crushed in the same interval of time . The machine automatically turns on as cups pass through the sensor which detects presence of cup and activates it's working .after the cup is crushed due to its reduction in size it passes easily through the small space given which is connected directly to the dispensor. All the subsystems are spatially interconnected to eachother.

### Notification to the user
|Interaction| Sensor| crushing of cups|
|---|---|---|
Energy interaction|No|Yes|
Data interaction|No|yes|
Material interaction|Yes|Yes|
Spatial interaction|No|Yes|

In the model there is  interaction between the sensor(which helps in the activation of machine) and in the displaying of number of cups crushed.To check whether the cup has been crushed and the statics is looked after by the sensor which is situated near the dispensor .

### Crushing of cups
|Interaction| Sensor| Notification to the user|
|---|---|---|
Energy interaction|No|yes|
Data interaction|No|Yes|
Material interaction|Yes|No|
spatial interaction|No|No| 

To notify the user about the completion of process after there cup has been crushed it displays the number of cups crushed.

## COMPONENT HIERARCHIC:-
(list of materials using and cost offered for them.) 

|sl.no|materials|cost(in rupees)|
|---|---|---|
|1|DC motor|155|
|2|IR sensor|50|
|3|LCD Display|130|
|4|Piston|150|
|5|Acrylic sheet(6"x6"/3mm)|340|
|6|aurdino mega|900|
|7|steel rod|300|
|8|steel sheet|200|
||||
||total|1925|

![LAYOUT](https://github.com/f-division-2019-2020-odd/Repo-08/blob/master/IMG-20191003-WA0067.jpg)