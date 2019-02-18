## Prioritised objectives 
sl.no|objectives
-----|----------
1|Interactive
2|Easy to use
3|Portability
4|Accuracy
4|Aesthetically pleasing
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
||interactive|+|due to its wheel motions it can draw straight lines and due to pulley system it can draw curves
||Easy to use|0|it has proper separated motors of straight lines and curves which give the user some better control on machine
||Portability|++|the systerm has wheels can be transported easily from one place to other
||accuracy|++|its integrated system of different parts gave machine an extraordinary accuracy
||Aesthetically pleasing|++|its beautiful combination of ropes, pulley and spring makes it aesthetically pleasing
# At last we got to know that the design which gets selected is design no 4.
![abc](https://user-images.githubusercontent.com/46913970/52945508-e1a0c980-3397-11e9-95d6-056bbc7f4148.jpeg)

## sub functions
![screenshot 315](https://user-images.githubusercontent.com/46931053/52932039-93c69a00-3374-11e9-9065-0e8754d7eae5.png)
![screenshot 317](https://user-images.githubusercontent.com/46931053/52932198-0172c600-3375-11e9-8e19-02a3e7320e5d.png)
## Clustering of sub-function
![screenshot 319](https://user-images.githubusercontent.com/46931053/52932454-c2914000-3375-11e9-8ba3-4609c3664a6a.png)
## List of sub-systems
sl.no|sub-system
-----|----------
1.|Energy unit
2.|storage unit
3.|Pattern formation unit
4.|Input unit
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
Type of interaction|sub system 2|Sub system 3|System 4
-------------------|------------|------------|--------
Energy interaction|0|0|0
Data interaction|0|1|1
Material interaction|1|0|0
Spatial interaction|1|0|0

Justification:energy has no intraction with storage and but it has intraction with input and data reciving 
## sub system 2
Type of interaction|sub system 1|Sub system 3|System 4
-------------------|------------|------------|--------
Energy interaction|0|0|0
Data interaction|0|1|1
Material interaction|1|0|0
Spatial interaction|1|1|0

Justification:sorage has no intraction with energy but has intract with input and data
## sub system 3
Type of interaction|sub system 1|Sub system 2|System 4
-------------------|------------|------------|--------
Energy interaction|0|0|0
Data interaction|1|1|1
Material interaction|0|0|0
Spatial interaction|0|1|0

Justification:it has intraction with storage and electrical input
## sub system 4
Type of interaction|sub system 2|Sub system 3|System 1
-------------------|------------|------------|--------
Energy interaction|0|0|0
Data interaction|1|1|1
Material interaction|0|0|0
Spatial interaction|0|0|0

Justification:
