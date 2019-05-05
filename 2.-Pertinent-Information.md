# Need statement
In a cargo warehouse there is a need of sorting different packages based on color. The warehouse manager is wishing to automate the process.  

# Pertinent information
## Introduction:-
The **Cargo Warehouse** Management allows to effectively manage and control the flow of cargo as it enters the warehouse. It is a comprehensive warehouse management system which combines powerful tracking and reporting features to manage inventory, shipping, receiving, labor, rates, billing and much more. Handling cargo goods is all about maintaining the physical integrity of the goods shipped, while respecting the rules of safety and security. Before shipping,cargos need to be sorted on the basis of color, shape, size, etc in order to handle different cargo types.
In order to sort cargos on the basis of color, color sorting machines are used on the production lines which separate items by their colors ,detecting the colours of things that pass before them using mechanical or pneumatic ejection devices to divert items whose colours do not fall within the acceptable range or which are desired to form a separate group from the rest. It is also essential to ensure whether the designed sorter machine is safe, efficient, durable and has low operation cost.
### Benefits of sorting machine:-
* **Automated**-Color sorting machine has automated process which allows industries to work efficiently and ensures effective time management irrespective of manual process. 
* **Control**-Manufacturers can easily decide and change the extent of color and texture difference to reject.
* **Speed**-Color sorter machine speeds up the overall process by removing human effects such as fatigue and strike.
* **Return on Investment(ROI)**- Color Sorter machines have an excellent ROI as they are near to one-time investment and require low maintenance.
* **Labour**-Automated machines reduce labour cost and management issues. Also it shortens the accepted error margin to a large margin which mainly comprises human errors. 

### Sources for information are:
1. https://youtu.be/H7HTQai7Wwg :This color sorting machines sorts different Skittles and M&Ms pieces and puts them into indiviual containers. It is made of an AVR microcontroller(Arduino Uno),color sensor, distance sensor, servo actuators, plastic frame tubes and a few custom 3D printed parts. It is based around pseudo-realtime programming which helps keep the system running smoothly.
2. https://youtu.be/KEzd0vXOQpc :This color sorting machine uses a specific micro controller called a Picaxe and the color sensing is done by a TCS34725 RGBC sensor from Adafruit. The hopper servo is used to grab a candy and transport to the chute which sits above the sensor. The IR setup is used as a switch to detect the candy. The LED lights and the sensor senses the color and puts in the correct container.
3. https://youtu.be/nG5NAef-0Qc :This color sorting machine requires ARDUINO TCS34725 and a servo motor. It also has a pick and place mechanism using robotic arm to pick a particular ball from a tray of colourful balls whose is then sensed using Arduino sensor and is then placed in its suitable container.
4. https://youtu.be/3jbuM10jQtA :This color sorting machine uses image processing for object sorting.This model contains a robotic arm to place the object in the conveyer belt. The color of the object is captured by a wireless camera and  MATLAB image processing technique is used to indicate and detect the color. Further a gate is there which drops the object from the conveyer to the suitable place.
5. https://youtu.be/2Ax0bqZjkeU :It is a Pneumatic color based Product Sorting System  which allows fast and efficient sorting of products not only on the basis of color but also on the basis of shape, size, weight, etc using Programmable Logic Controller(PLC). The PLC coordinates with sensors and piston valves in order to achieve the deired functionality and demonstrate the fully automated Color Based Product Sorting System. 
## Existing solution
1. ### M1000 Series Color Sorter
![](http://milltecmachinery.com/wp-content/uploads/2018/04/m1000-color-sorter.png)

MILLTEC M1000 Series Color Sorter  is suitable for any type of Rice & Grains (Wheat, Dal) with ReRe Sorting Option. It has 15″ Linux based user friendly Graphic user interface (GUI). Product’s scanning speed is 13000 lines/sec. This product has auto calibration feature with auto setting & auto sorting control.

2. ### MR3000 Series Color Sorter
 
![](http://milltecmachinery.com/wp-content/uploads/2018/09/hdhc-color-sorter.png)

MILLTEC HDHC Series Color Sorting machine is a Hetero Chromatic Sorter for suitable Rice, Pulses Seeds, Grains (small size).It has double vision system (6144 pixel HD cameras) allows checking on both sides, detecting even the slightest difference with 0.01 mm HD resolution. Auto Calibration feature with Plain Chute Mechanical Design.

3. ### Trichromatic Color Sorter

![](https://www.google.co.in/imgres?imgurl=https%3A%2F%2Fcpimg.tistatic.com%2F02717225%2Fb%2F21%2FTrichromatic-Color-Sorter.jpg&imgrefurl=http%3A%2F%2Fwww.marksorter.com%2Ftrichromatic-color-sorter-2717225.html&docid=p00IyySgNo68qM&tbnid=5McdN-S1Kqs27M%3A&vet=10ahUKEwi4x--dm6DgAhWIdn0KHbs1A-cQMwhAKAAwAA..i&w=500&h=500&bih=657&biw=1366&q=Trichromatic%20Color%20Sorter&ved=0ahUKEwi4x--dm6DgAhWIdn0KHbs1A-cQMwhAKAAwAA&iact=mrc&uact=8)

Mark Color Sorter has been established in Coimbatore as a Color Sorter manufacturing company in South India. This business model is based on the accomplishment of Color Sorter Machine markets in all over India and abroad.
The Power Requirement for this model is 10 KWA and the body Material used is Stainless Steel. The Cabin Dimension is 14 x 10 x 8(inches).No of Camera used is 14.
## Working Principle
### Components required
 TCS230 TCS3200 Color Sensor,
Arduino Nano, Breadboard and Jump Wires , Servo Motor, Switch and Power Jack.
* **Arduino Nano**-The Arduino Nano is a small, complete, and breadboard-friendly board based on the ATmega328P (Arduino Nano 3.x). It has more or less the same functionality of the Arduino Duemilanove, but in a different package. It lacks only a DC power jack, and works with a Mini-B USB cable instead of a standard one. 
* **Breadboard**-A breadboard is a solderless device for temporary prototype with electronics and test circuit designs. Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate.
* **Jump wire**-A jump wire (also known as jumper wire, or jumper) is an electrical wire, or group of them in a cable, with a connector or pin at each end (or sometimes without them – simply "tinned"), which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other components.
* **Servo motor**-A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration. It consists of a suitable motor coupled to a sensor for position feedback.

|SI.No|Components Required|Working principle|
|-----|-------------------|-----------------|
|1.   |Arduino Nano       |Arduino Nano comes with a crystal oscillator of frequency 16 MHz. It is used to produce a clock of precise frequency using constant voltage. Functions like pinMode() and digitalWrite()  are used to control the operations of digital pins while analogRead() is used to control analog pins.|
|2.   |Breadboard         |It is a solderless device for temporary prototype with electronics and test circuit designs and is used for interconnecting different electronic components by inserting their leads or terminals into the holes.|
|3.   |  Jump wire        |It is used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other components.|
|4.   | Servo motor       |A servomotor is a rotary actuator or linear actuator that allows for precise control of angular or linear position, velocity and acceleration.|


### Links

https://howtomechatronics.com/projects/arduino-color-sorter-project/

https://instructables.com/

https://engineersgarage.com/

https://forum.arduino.cc/

https://forum.adafruit.com/

http://academicscience.co.in/admin/resources/project/paper/f201710161508140921.pdf
