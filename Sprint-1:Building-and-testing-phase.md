# UNSORTED STORING UNIT
## Building Phase
## FABRICATION PLAN
1. Wooden Stand
1. 2 acrylic sheet valves
1. Plastic funnel
1. Servo motor


For unsorted storing unit, we use a plastic funnel connected to a stand in which the height of the funnel can be varied.
The stand has to sections. One section holds the funnel and the valve connected to it. Second section holds the second valve. A servo motor is connected to the second valve and when the shaft of the motor rotates,the valve rotates as well.There is a hole in both the valves. Unsorted marbles are placed in the funnel. During the movement of the second valve when the hole in the second valve coincides with the hole of the first valve marble slides down in the sensing unit. 
## INTERACTION ASPECT DETAILS

| |Sub System 2|Sub System 3|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction|0|0|0|
|Data Interaction|0|0|0|
|Material Interaction|1|0|0|
|Spatial Interaction|1|0|0|


Explanation:Sub system 1 and Sub system 2 have material as well as spatial interaction because the stored balls need to be take to the sensing unit for color identification.


## PROGRAM
#include<Servo.h>

Servo myservo3;

int m1;

void setup()

{
  
  myservo3.attach(11);
 
}

void loop() 

{ 

     //loop for opening of valve

        for(m1=0;m1<=120;m1+=1)

       {
          myservo3.write(m1);

          delay(50);

       }

       delay(1000);
}



## SUBSYSTEM PHOTO
### IMAGE 1
![](https://user-images.githubusercontent.com/46927928/57191539-99c82200-6f44-11e9-968e-14b619ae1571.png)
### IMAGE 2
![](https://user-images.githubusercontent.com/46927928/57191568-bfedc200-6f44-11e9-88e2-f6ff69e7d0ed.png)

## Functionality test
All the unsorted marbles are stored in the storing phase.As soon as the system is turned ON,the second valve connected to the motor rotates and when the holes of the 1st and the 2nd valve collides, a marble falls into the sliding portion where further operations are performed.Thye functionality test was showed to our guide on 31st March. 
