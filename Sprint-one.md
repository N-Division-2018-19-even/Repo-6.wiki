# **Movement system:**

### Fabrication plan:

We require 4 foam strips of length 40 cm and breadth 5 cm  and another 4 of length 30 and 5 cm which should be fabricated using hexa tool and for two them we should have a 4 cm hole in the middle so that we can fix the dc motors. and all the 8 motors should be attached to form 2 square frames using L clamps and nuts and bolts.

### Photo of the system:
![1e48e6f4-ce24-4eb4-8627-252f7dc1d812](https://user-images.githubusercontent.com/46956369/57353318-aedfc380-7185-11e9-8516-dbddaf25ce67.jpg)

ARDUINO CODE 

//this is arduino code//`

/*-----------------------code start here -------------------------------------*/

int outPin1 = 5;     //motor1 

int outPin2 = 7;    //motor1

int outPin4 = 10;   //motor2 

int outPin3 = 12;   //motor2 

char bt = 0;       //BT  

/*------------------------------------------------------------------------------*/ 

void setup()

{ 

Serial.begin(9600); 

pinMode(outPin1,OUTPUT); 

pinMode(outPin2,OUTPUT); 

pinMode(outPin3,OUTPUT); 

pinMode(outPin4,OUTPUT); 

} 

void loop() 

{ 

if (Serial.available() > 0) 

{ 

 bt = Serial.read(); 

 /*________________________________________________________________________*/ 

 if(bt == 'F')        //move forwards 

 { 

   digitalWrite(outPin1,HIGH); 

   digitalWrite(outPin2,LOW); 

   digitalWrite(outPin3,LOW); 

   digitalWrite(outPin4,LOW); 

 } 

 else if (bt == 'B')       //move backwards 

 { 

   digitalWrite(outPin1,LOW); 

   digitalWrite(outPin2,HIGH); 

   digitalWrite(outPin3,LOW); 

   digitalWrite(outPin4,LOW); 

 } 

 else if (bt == 'S')     //stop!! 

 {    

   digitalWrite(outPin1,LOW); 

   digitalWrite(outPin2,LOW); 

   digitalWrite(outPin3,LOW); 

   digitalWrite(outPin4,LOW); 

 } 

 else if (bt == 'R')    //right 

 { 

   digitalWrite(outPin1,LOW); 

   digitalWrite(outPin2,LOW); 

   digitalWrite(outPin3,HIGH); 

   digitalWrite(outPin4,LOW); 

 } 

 else if (bt == 'L')     //left 

 { 

   digitalWrite(outPin1,LOW); 
 
  digitalWrite(outPin2,LOW); 
 
  digitalWrite(outPin3,LOW); 
 
  digitalWrite(outPin4,HIGH); 
 } 
 
else if (bt == 'I')    //forward right 
 
{ 
   digitalWrite(outPin1,HIGH); 
 
  digitalWrite(outPin2,LOW); 
 
  digitalWrite(outPin3,HIGH); 
 
  digitalWrite(outPin4,LOW); 
 } 
 
else if (bt == 'G')    //forward left 
 
{ 
 
  digitalWrite(outPin1,HIGH); 
 
  digitalWrite(outPin2,LOW); 
 
  digitalWrite(outPin4,LOW); 
 
  digitalWrite(outPin3,HIGH); 
 
} 
 
else if (bt == 'J')    //borward right 
 
{ 
 
 
 digitalWrite(outPin1,LOW); 
 
  digitalWrite(outPin2,HIGH); 
 
  digitalWrite(outPin3,HIGH); 
 
  digitalWrite(outPin4,LOW); 
 
} 
 
else if (bt == 'H')    //borward left 
 
{ 
 
  digitalWrite(outPin1,LOW); 
 
  digitalWrite(outPin2,HIGH); 
 
  digitalWrite(outPin4,LOW); 
 
  digitalWrite(outPin3,HIGH); 
 
} 
 
} 
}
 



 