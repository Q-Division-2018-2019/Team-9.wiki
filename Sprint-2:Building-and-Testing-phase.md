# SLIDING PART
## Building Phase
## FABRICATION PLAN
1. 3 acrylic sheets
1. Color sensor
1. Connecting wires
1. HIGH foam sheet gate
The acrylic sheets are sent for **laser cutting** and are joined using **cyano acrylate glue**.2 Holes of thickness 2 mm are **drilled** for the wires to pass through it. Color sensor is placed at the base. The whole portion is covered using a black chart paper to prevent IR rays to pass inside the sensing portion when the marble is being sensed. Gates are high foam sheet are used to stop the marble.

A marble is dropped into the sliding portion. The marble travels down. The gates stop the path of the marble towards the end .Color sensor detects the color and the gate opens.  



## INTERACTION ASPECT DETAILS
| |Sub System 1|Sub System 3|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction|0|0|0|
|Data Interaction|0|1|1|
|Material Interaction|1|1|0|
|Spatial Interaction|1|1|0|


Explanation: Sub system 1 and sub system 2 have material and spatial interaction because the marbles in the storing unit need to be transferred to the sensing unit. Sub system 2 and sub system 3 have data, spatial and material interaction because the sorted marbles need to be taken to the sorting unit to place it in the right container according to its identified color. Sub system 2 and sub system 4 have data interaction because the the display unit should give signal that after the marble gets into the container. 

### COLOR SENSOR USED
![](https://user-images.githubusercontent.com/46927928/57191758-a77ea700-6f46-11e9-8048-28da90bdfccb.jpg)

## PROGRAM
const int s0=13;

const int s1=12;

const int s2=8;

const int s3=7;

const int out=6;

int redLed=2;

int greenLed=3;

int blueLed=4;

int yellowLed=5;

int red=0;



int green=0;

int blue=0;

void setup()

{
  Serial.begin(9600);

  pinMode(s0,OUTPUT);

  pinMode(s1,OUTPUT);

  pinMode(s2,OUTPUT);

  pinMode(s3,OUTPUT);

  pinMode(out,INPUT);


  pinMode(redLed,OUTPUT);

  pinMode(greenLed,OUTPUT);

  pinMode(blueLed,OUTPUT);

  pinMode(yellowLed,OUTPUT);

  digitalWrite(s0,HIGH);

  digitalWrite(s1,HIGH);
}

void loop()
{

  color();

  Serial.print("R INTENSITY:");

  Serial.print(red,DEC);

  Serial.print("  G INTENSITY:");

  Serial.print(green,DEC);

  Serial.print("  B INTENSITY:");

  Serial.print(blue,DEC);

  Serial.println();

  if(red<blue&&red<green &&blue>green)

   {

    Serial.println("-YELLOW COLOR-");

    digitalWrite(yellowLed,HIGH);

    digitalWrite(greenLed,LOW);

    digitalWrite(blueLed,LOW);

    digitalWrite(redLed,LOW);
   }

   else if(blue<red &&blue<green&&green<red)
   {

    Serial.println("-BLUE COLOR-");

    digitalWrite(redLed,LOW);

    digitalWrite(greenLed,LOW);

    digitalWrite(blueLed,HIGH);

    digitalWrite(yellowLed,LOW);

   }

   else if(green>red&&green>blue &&blue<red)

   {

    Serial.println("-GREEN COLOR-");

    digitalWrite(redLed,LOW);

    digitalWrite(greenLed,HIGH);

    digitalWrite(blueLed,LOW);

    digitalWrite(yellowLed,LOW);

   }

   else

   {

      Serial.println("-RED COLOR-");

      digitalWrite(redLed,HIGH);

      digitalWrite(greenLed,LOW);

      digitalWrite(blueLed,LOW);

      digitalWrite(yellowLed,LOW);

   }

     delay(300);

     digitalWrite(redLed,LOW);

     digitalWrite(greenLed,LOW);

     digitalWrite(blueLed,LOW);

     digitalWrite(yellowLed,LOW);

    delay(2000);

}

void color()

{

    digitalWrite(s2,LOW);

    digitalWrite(s3,LOW);

    red=pulseIn(out,digitalRead(out)==HIGH?LOW:HIGH);

    digitalWrite(s3,HIGH);

    blue=pulseIn(out,digitalRead(out)==HIGH?LOW:HIGH);

    digitalWrite(s2,HIGH);  

    green=pulseIn(out,digitalRead(out)==HIGH?LOW:HIGH);

  }



## SUBSYSTEM PHOTO

![](https://user-images.githubusercontent.com/46927928/57191577-cb40ed80-6f44-11e9-8af1-c3b1846fe251.png)
## Functionality test
As soon as the marble falls on the sliding portion,it gets stopped by the two gates on the way of the marble. Just above the gates the color sensor is placed which detects the color of the marble and gives signal to the corresponding LED. When the color of the marble is detected, one of the gate opens forcing the marble to slide down towards the sorting part.The functionality of this part was shown to the guide on 3rd April. 

