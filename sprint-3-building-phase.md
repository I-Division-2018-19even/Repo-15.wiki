# Drawing sub sys
## Fabrication plan
* funnel
* acrylic sheet
* nuts and volts
* pulley
* pulley belt
* nylon pipe
* dc motor
* stepper motor
* 2 channel relay
## interaction aspect detail
### energy interaction
* 2 channel relay and stepper motor was supplied with 12V power.
### Data interaction 
* the stepper motor and 2 channel relay was sent data from audino about the required movement and control
* the input was given from MIT app we have built
## code
#include<Servo.h>

Servo s1;
const int a = 6;
const int b = 7;
const int c = 8;
const int d = 9;
const int e = 10;
const int f = 11;

void setup(){
  s1.attach(2);
  pinMode(6,OUTPUT);
pinMode(7,OUTPUT);
pinMode(8,OUTPUT);
 pinMode(9,OUTPUT);
pinMode(10,OUTPUT);
pinMode(11,OUTPUT);
Serial.begin(9600);
  }

 
 void loop(){
  int angle;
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
        digitalWrite(a,LOW);    // STOP
        digitalWrite(b,LOW);
        digitalWrite(c,LOW);
        digitalWrite(d,LOW); 
      
       }
       else if( g == '6')
       {
        digitalWrite(e,HIGH); // 3rd  MOTOR
        digitalWrite(f,LOW);    // CLOCK
        delay(1100);
         digitalWrite(e,LOW); // 3rd  MOTOR
        digitalWrite(f,LOW);
       }

       else if( g == '7' )
       {
        digitalWrite(e,LOW);    // COUNTERCLOCK
        digitalWrite(f,HIGH);
        delay(1100);
        digitalWrite(e,LOW);    // COUNTERCLOCK
        digitalWrite(f,LOW);
       } 

     else if( g == '8')
        {
            for( angle =0 ; angle <=30 ; angle++ )
              {
                s1.write(angle);
                delay(10);
              }
        }
        else if( g == '9')
        {
            for( angle =30 ; angle >=0 ; angle-- )
              {
                s1.write(angle);
                delay(10);
              }
        }
  }
## pic of sub sys
![20190506_125836](https://user-images.githubusercontent.com/46931053/57211961-c2f9b880-6fff-11e9-906d-e01f9f406599.jpg)
