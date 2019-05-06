# SORTING PORTION
## Building Phase
## FABRICATION PLAN
1. 1 acrylic sheet
1. 3 5mm High density foam
1. 2 aluminium sheet pieces
1. 2 small high density foam
1. Servo motor
The **acrylic sheet** is sent for** laser cutting**. The high density foam sheet is used cut according to its appropriate size. The **aluminium sheets** are cut using the **aluminium sheet cutter**. A hole is **drilled** at the sensor for 1 piece of the high density foam sheet which serves the purpose of the gate. The aluminium sheet is placed on the acrylic sheet which acts as a barrier.The servo motor is placed at the base of the acrylic sheet and its shaft is fixed to the gate. Other two high density foam sheets are fixed at the corner using **cyano acrylate** glue to prevent the marble from falling at the corners. 

The marble after its color is sensed the gate aligns itself in the appropriate direction. The marble rolls over the sorted are to fall in its respective container.



## INTERACTION ASPECT DETAILS

| |Sub System 1|Sub System 2|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction|0|0|0|
|Data Interaction|0|1|0|
|Material Interaction|0|1|0|
|Spatial Interaction|0|1|1|


Explanation:  Sub system 2 and sub system 3 have data, spatial and material interaction because the unsorted marbles need to be sensed on the basis of its color.Sub system 3 and sub system 4 have spatial interaction.



## PROGRAM
#include<Servo.h>


Servo myservo1;

Servo myservo2;

Servo myservo3;

int m1=0,m3=0;

int m2=0;

void setup()

{

  myservo1.attach(9);

  myservo2.attach(10);

  myservo3.attach(11);

  Serial.begin(9600);

  pinMode(5,OUTPUT);

}

void loop() 

{ 

     //closing of gate

        for(m2=150;m2<=180;m2+=1)

      {

          myservo1.write(m2);

          delay(75);

      }

     //loop for valve

        for(m1=0;m1<=120;m1+=1)

       {

          myservo3.write(m1);

          delay(35);

       }
       motor1();

       delay(1000);

      //alignment of the main gate in the suitable direction 

      //opening of valve
      for(m2=180;m2>=150;m2--)

      {

        myservo1.write(m2);

        delay(1);

      }

   delay(2000);

}

void motor1()

{

  for(m3=90;m3<=170;m3++)

  myservo2.write(m3);

  delay(5);

}

void motor2()

{

  for(m3=90;m3>=56;m3--)

  myservo2.write(m3);

  delay(5);

}

void motor3()
{

  for(m3=90;m3<=92;m3++)

  myservo2.write(m3);

  delay(5);

}

void motor4()

{

  for(m3=90;m3<=127;m3++)

  myservo2.write(m3);

  delay(5);

}



## SUBSYSTEM PHOTO
![trapezium](https://user-images.githubusercontent.com/47177845/57205583-350cd600-6fdd-11e9-833b-a8c6c4f97e13.png)

### IMAGE 1
![](https://user-images.githubusercontent.com/46927928/57191596-fd524f80-6f44-11e9-89c6-9fd6831333f4.png)
### IMAGE 2
![](https://user-images.githubusercontent.com/46927928/57191599-07744e00-6f45-11e9-9d4d-1f4308d8f129.png)
## Functionality Test
Just after the color of the marble is sensed, the gate in the sorting part opens first according to its particular direction and then only the gate in the sliding portion opens.The functionality of this subsystem was shown to our guide on 5th April. 