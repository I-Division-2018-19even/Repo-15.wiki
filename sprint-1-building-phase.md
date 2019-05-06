# Moving sub system
## Fabrication plan
* Nuts and bolts
* wheels 
* c clamp(aluminium)
* stepper motor
* pulley belt mechanism
* 2 dc motors
* 2 dummy shaft

## interaction aspect details
### ENERGY INTERACTION 
* Both the dc motors had to be given 12v supply 
### DATA INTERACTION
* The motors have to be given instructions when to be in motion and in which direction

## code

void setup(){
 
  pinMode(6,OUTPUT);
pinMode(7,OUTPUT);
pinMode(8,OUTPUT);
 pinMode(9,OUTPUT);

Serial.begin(9600);
  }

 
 void loop(){
  
  char g = Serial.read();

  Serial.println(g);

  if( g == '1')
    {
        digitalWrite(a,HIGH);
        digitalWrite(b,LOW);    // 2 CLOCKWISE
         digitalWrite(c,HIGH);     // FORWARD
        digitalWrite(d,LOW);
        
    }

   else if( g == '2' )
    {
        digitalWrite(a,LOW);
        digitalWrite(b,HIGH);    // 2 CLOCKWISE
         digitalWrite(c,LOW);     // BACKWARD
        digitalWrite(d,HIGH);
       
    }

    else if( g == '3' )
    {
         digitalWrite(a,HIGH);
        digitalWrite(b,LOW);    
        digitalWrite(c,LOW);     // RIGHT
        digitalWrite(d,LOW);
       
       
    }

       else if( g == '4')
       {
        digitalWrite(a,LOW);
        digitalWrite(b,LOW);    
        digitalWrite(c,HIGH);     // LEFT
        digitalWrite(d,LOW);
       
       }
  else if( g == '5')
       {
## pic of sub system
![IMG20190506111205](https://user-images.githubusercontent.com/46931053/57209546-7cec2700-6ff6-11e9-9a1b-856b852283d4.jpg)
