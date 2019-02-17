 ## Problem definition

Devise a sorting machine which sorts **multi-color** marbles **as soon as possible** with a **portable** system.
 The machine should sort around **5-6 items per minute** of at least **5 colors**. The weight of the machine is around **2-3 kg** with dimensions of around **`40*25*40` cubic.cms**.The marble to be sorted should not exceed **diameter of 4 cms** and **weight of around 5 grams**. The unsorted marbles are placed in a container near colour sensors which after being sensed gets collected in **assigned container** and provides an **alert signal** at the end of the process.Also **count the number of marbles of each color** that are sorted.

### List the inputs outputs of the system and represent black box model 

|Inputs|Outputs|
|------|-------|
|Power supply|Heat energy|
|Unsorted marbles|Sorted marbles|
|ON/OFF|Sorting|

###  Black Box

![](https://user-images.githubusercontent.com/46927928/52645378-acfbc080-2f06-11e9-988f-334b42053bdd.png)

### List the function of the system

|Sl no|Functions|
|-----|---------|
|1|Place the marbles|
|2|Sensing the color|
|3|Storing it on the basis of identified color|
|4|Signal after the completion|
|5|Counting and displaying the number of marbles|

### User-System Interaction Table 
|Functions|Sub-functions|
|---------|-------------|
|Storing|To store the marbles and dispense each marble one by one.|
|Sensing|To identify the color of marble.|
|Storing|To store the marble in a given container on the basis of identified color.|
|Display|Display an alert signal after all the marbles get sorted and the number of marbles of each color.|
###  Function tree


![](https://user-images.githubusercontent.com/46927928/52864907-4e7e4e80-3161-11e9-97aa-34784a9daaa4.png)

### The glass box representation of the system in terms of functional blocks 


![](https://user-images.githubusercontent.com/46927928/52643629-72445900-2f03-11e9-8b26-0e2feec8aadf.jpg)


### Morphological chart by exploring the other alternative means of achieving the functions

|Sl.no|Function|Mean1|Mean2|Mean3|Mean4|
|-----|--------|-----|-----|-----|-----|
|1|Placing the stored unsorted marbles|Grippers|Manually|Robotic arm|Hoppers|
|2|Colour Sensing|Photo-voltaic Sensors|RGB sensors|Image processing|
|3|Sorting marbles|Sliding gates|Stepper motor|Bevel gears|
|4|Alert signal|Buzzer|Voice|LED|Message|
|5|Display|Screen|Message|Email|Voice|

## Concept designs

### Concept 1

![111](https://user-images.githubusercontent.com/47177845/52853563-f97f1000-3141-11e9-82a6-e70b9730e4fb.jpg)

* Hoppers
* Photo voltaic sensors
* LED for alert signal
* Display screen


The hoppers stores the unsorted marbles which rolls one by one near the photo-voltaic sensors for sensing. After sensing, the stepper motor rotates to an angle where the storage of the colour to be sorted is present. The marble rolls down there and gets sorted. At the end of the process LED signal shows the end of the process and the display screen counts the number of marbles sorted.

### Concept 2

![222](https://user-images.githubusercontent.com/47177845/52853568-fc7a0080-3141-11e9-9757-9614ef0a3d97.jpg)

* Manual placing
* Color sensors
* Voice alert
* Voice message


Unsorted marbles are put for sorting manually. After the colour sensing by colour sensors, the marble is pushed out of the box and gets rolled over the slide. The slide has gate opening for each colour over the slide which according to the sensed color  opens and and throws the marble on the suitable container. It gives a voice message after the completion of task and the count for number of marbles sorted.

### Concept 3
 
![](https://user-images.githubusercontent.com/46927928/52854313-0a308580-3144-11e9-8b6e-d3e42307bc48.jpg)

* Robotic Arm
* RGB sensors
* Message display


The marbles are placed over the conveyer belt by the robotic arm for the colour sensing by RGB sensors. The gate which is coded for the particular colour closes which are over the conveyer belt and hence sorts the marbles. It gives a message on the device it is connected to about the completion of process and the marble numbers.

### Concept 4

![](https://user-images.githubusercontent.com/46927928/52854387-4237c880-3144-11e9-997a-8a5f8a273855.jpg)

* Grippers
* Color sensors
* Buzzer


The tube holds the unsorted marbles and releases one by one the marbles over the conveyer belt, which moves near the grippe. The gripper then senses the colour due to presence of colour sensors within it and stores in itself where the assigned slot for that colour is. It gives a buzzer sound after end of process.