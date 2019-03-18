## PROBLEM DEFINITION
We have to design a Rangoli making machine for a boy who is going to take part in Rangoli competition to show his talent of creating a Rangoli with a robotic machine which has to be affordable,which has to consume less time, it has to be portable and user friendly,it has to be aesthetically pleasing.All people above age of 10 must be able to use it with ease.Its cost cannot exceed rupees 4000.Its dimensions are approximately 30 x 20 x 15 cubic cm.Its weight will be approximately of 2kg. And it has to cover an area close to 2 x 2 sq-feet.The machine must be controlled from a defnite distance by receiving signals.The user must be able to select the pattern out of which the are pre-installed.User must be able to select the colours of his choice out of the available 2 or 3 colours and the machine should give an indication when the color in one of the container is over. 
## Input/Output table of sysyem
INPUT|OUTPUT
-----|------
Electrical energy|Rangoli pattern
code and instructions|Heat energy
Rangoli|light and sound energy

## Black box
![screenshot 263](https://user-images.githubusercontent.com/46931053/52653779-b42aca80-2f16-11e9-80dd-34ee81d8319a.png)
## User case Diagram
![screenshot 280](https://user-images.githubusercontent.com/46931053/52667764-c0734f80-2f37-11e9-8819-15a35845ee0f.png)
## User interaction-System behavior table
### 1. Storage
User|System
----|------
fill Rangoli|indicate when container is full
refill|when container become empty
### 2. ON/OFF
User|System
----|------
on|system activated
off|system closed
### 3. Instructions
User|System
----|------
Give direction instructions of the movement of rangoli dropper|Move accordingly
Instruction for the opening and closing of dropper valve|opening/closing of valve accordingly
Instruction for changing colour|colour changes
## Function Tree
![screenshot 299](https://user-images.githubusercontent.com/46931053/52687910-e91c3900-2f79-11e9-976b-793068ec3da8.png)

## Glass box
![screenshot 296](https://user-images.githubusercontent.com/46931053/52687659-f553c680-2f78-11e9-85c3-ac45417536e3.png)


## Main Functions
sl.no|main function|sub functions
-----|-------------|-------------
1|Electrical energy supply and on/off of system|electric current starts and stop flowing
2|storage and and checking of availability|Store and refill rangoli powder when needed
3|Giving instructions|movement of rangoli dropper and opening and closing of its valve

## Morphological chart
SL.no|Function|Mean 1|Mean 2|Mean 3|Mean 4
-----|--------|------|------|------|------
1|Energy input|DC supply Battery|power supply adapter|solar panel battery|Ac supply 
2|Storage unit of rangoli|Funnel|Inclined tray|cuboidal|cylinderical
3|if accepting signal for on/off|Bluetooth|Wi fi|RF Module|Ardunio
4|Signal send by|Laptop|Mobile|remote|
5|Indication after completion|LED|sound beep|Display messege|vibration
6|input|switch|voice|signal sensor|switch
7|Motor use |DC motor|servo motor|Ac motor|Stepper motor
8|Movement of rangoli pen|uniform |step wise|x-y plane|
9|Micro controller|Aurdino|Rapsberry|ARM prossesser|NXP
10|Programming language|c language|python|Simulink programme|Arduino
## Conceptual Design(diagram)
### Design 1
![whatsapp image 2019-02-18 at 15 06 24](https://user-images.githubusercontent.com/46913970/52941861-c762ed80-338f-11e9-8267-5a89c10c8091.jpeg)
### Design 2
![whatsapp image 2019-02-18 at 15 06 24 1](https://user-images.githubusercontent.com/46913970/52942071-40fadb80-3390-11e9-9557-778c030f69f4.jpeg)
### Design 4
![WhatsApp Image 2019-03-17 at 22 00 58](https://user-images.githubusercontent.com/46931053/54508921-ab8e3f80-496d-11e9-86fd-536bfb49552f.jpeg)

### Design 3
![whatsapp image 2019-02-18 at 15 06 25 1](https://user-images.githubusercontent.com/46913970/52942547-3260f400-3391-11e9-9eec-fee0635e28cc.jpeg)
