## Prioritised objectives 
sl.no|objectives
-----|----------
1|Interactive
2|Easy to use
3|Portability
4|Accuracy
5|Aesthetically pleasing
## Weightage of stated Objectives
Objective|Weightage
---------|---------
Interactive|6
Easy to use|8
Portability|7
Accuracy|9
Aesthetically pleasing|5


# PUGH chart
Objective|weightage|design idea 1|design idea 2|design idea 3|design idea 4
---------|---------|-------------|-------------|-------------|-------------
Interactive|6|--|+|DATUM|+
easy to use|8|0|0|DATUM|0
Portability|7|+|0|DATUM|++
accuracy|9|-|+|DATUM|++
Aesthetically pleasing|5|++|+|DATUM|++
+score||17|20|DATUM|48
-score||-21|0|DATUM|0
Total||-4|20|0|48

## Justification of Pugh chart
Design idea no|Objective|score given|justification
--------------|---------|-----------|-------------
1|||
||interactive|--|This can draw only one Pattern present on the plate
||Easy to use|0|this does not allow the user to sketch dimensions of his choice as the user wants
||Portability|+|weight of the system is less and can be carried easily easily from one place to other
||accuracy|-|IT cannot draw any random pattern
||Aesthetically pleasing|++|Its conical finish makes it aesthetically pleasing
2|||
||interactive|+|It is semi automated machine which can draw curves and straight lines
||Easy to use|0|just like design 3(datum) the dimensions of the curve are with in a certain limit
||Portability|0|the system is very bulky due to its structure
||accuracy|+|the container on the system has two degree of freedom and can draw any pattern on floor with limitations
||Aesthetically pleasing|+|the machine has design like a modern automobile
3|||
||interactive|**|DATUM|
||Easy to use|**|DATUM|
||Portability|**|DATUM|
||accuracy|**|DATUM|
||Aesthetically pleasing|**|DATUM|
4|||
||interactive|+|due to its wheel motions it can draw straight lines in forward and backward direction and also in form curves due to wheels and and due to its pulley it can draw straight line in left and right direction also
||Easy to use|0|it has proper separated motors of straight lines both for left/right and forth/backward direction and curves which give the user some better control on machine
||Portability|++|the systerm has wheels can be transported easily from one place to other
||accuracy|++|its integrated system of different parts gave machine an extraordinary accuracy
||Aesthetically pleasing|++|its beautiful combination of pulley belt , pulley , wheels and other thing makes it aesthetically pleasing
# At last we got to know that the design which gets selected is design no 4.
![WhatsApp Image 2019-03-17 at 22 00 58](https://user-images.githubusercontent.com/46931053/54508921-ab8e3f80-496d-11e9-86fd-536bfb49552f.jpeg)

## sub functions
![screenshot 328](https://user-images.githubusercontent.com/46931053/53066422-ce0b7500-34f5-11e9-8d6c-12f04fe561ee.png)


![screenshot 330](https://user-images.githubusercontent.com/46931053/53066516-3c503780-34f6-11e9-9fde-940fee1e0d8b.png)

## Clustering of sub-function
![screenshot 332](https://user-images.githubusercontent.com/46931053/53066769-4f173c00-34f7-11e9-99d0-bfdd64241ecb.png)
## List of sub-systems
sl.no|sub-system|name
-----|----------|----
1.|Moving unit(involves linear and circular motion)| Basavaraj Managur
2.|control unit| A Sri Akhil
3.|Drawing unit(storage,changing colour)| Ashutosh kumar bajaj and Aravind 
# Functional tree Vs Component hierarchy
sl.no|Functions|components
-----|---------|----------
1.|Energy input|Dc battery supply
2.|Movement of container|rope,Pulley and spring machanism
3.|Storage unit |funnel
4.|accept signal for on and off|Bluetooth
5.|indication |LED
6.|signal send by|Mobile
7.|Change colour|servo motor
8.|Micro controller|Audino mega 2560
# System interaction details table
## Sub system 1
Type of interaction|sub system 2|Sub system 3
-------------------|------------|------------
Energy interaction|0|0
Data interaction|1|0
Material interaction|1|1
Spatial interaction|0|1

Justification:energy Here in this case there are two different types of movement working simultaneously,one is circular motion and the linear motion.circular motion through pulley and spring, linear motion through wheel movement.Also there is no energy transmitted between the subsystems.And interaction between moving,drawing with the sensing unit.
## sub system 2
Type of interaction|sub system 1|Sub system 3
-------------------|------------|------------
Energy interaction|0|0
Data interaction|1|1
Material interaction|1|0
Spatial interaction|0|0

Justification:It is clear that there and interaction with the sensing unit with the other two sub-systems,but this interaction is only through sending and receiving signals,but not physical. 
## sub system 3
Type of interaction|sub system 1|Sub system 2
-------------------|------------|------------
Energy interaction|0|0
Data interaction|0|1
Material interaction|1|0
Spatial interaction|1|0

Justification:There is no transmitted energy from either of the subsystems to drawing unit ,the input is given by the user in the form of switch and hence there is a non-physical contact is made between (circular and linear motion) using bluetooth.

