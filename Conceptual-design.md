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
|Placing|To store the marbles and dispense each marble one by one.|
|Sensing|To identify the color of marble.|
|Storing|To store the marble in a given container on the basis of identified color.|
|Display|Display an alert signal after all the marbles get sorted and the number of marbles of each color.|
###  Function tree


![](https://user-images.githubusercontent.com/46927928/52570394-54122680-2e39-11e9-9646-899f627d2657.png)


### The glass box representation of the system in terms of functional blocks 


![](https://user-images.githubusercontent.com/46927928/52643629-72445900-2f03-11e9-8b26-0e2feec8aadf.jpg)


### Morphological chart by exploring the other alternative means of achieving the functions

|Sl.no|Function|Mean1|Mean2|Mean3|Mean4|
|-----|--------|-----|-----|-----|-----|
|1|Placing|Grippers|Conveyer belt|Robotic arm|Hopers|
|2|Colour Sensing|Photo-voltaic Sensors|Infrared sensors|Image processing|
|3|Alert signal|Buzzer|Voice|LED|Message|
|4|Display|Screen|Message|Email|Voice|

## Concept designs

### Concept 1

![33](https://user-images.githubusercontent.com/47177845/52682815-c6ccf000-2f66-11e9-8aaa-403401b9a891.jpg)

The hoppers keep the storage of the unsorted marbles which rolls one by one near the photo-voltaic sensors for sensing. After sensing, the stepper motor rotates to an angle where the storage of the colour to be sorted is present. The marble rolls down there and gets sorted. At the end of the process LED signal shows the end of the process and the display screen counts the number of marbles sorted.

### Concept 2

![22](https://user-images.githubusercontent.com/47177845/52682712-5e7e0e80-2f66-11e9-95d0-0843f1646046.jpg)

Unsorted marbles are put for sorting manually. After the colour sensing by colour sensors, the marble is pushed out of the box and the from mover makes the marble roll over the slide which has gates opening for each colour over the slide and hence collects the marbles. It gives a voice message for the completion of the task and the count for number of marbles sorted.

### Concept 3
 
![11](https://user-images.githubusercontent.com/47177845/52682624-19f27300-2f66-11e9-9454-565a47da1523.jpg)

The marbles are placed over the conveyer belt by the robotic arm for the colour sensing by infrared sensors. The gate which is coded for the particular colour closes which are over the conveyer belt and hence sorts the marbles. It gives an message on the device it is connected to about the completion of process and the marble numbers.

### Concept 4

![44](https://user-images.githubusercontent.com/47177845/52682914-1ca19800-2f67-11e9-8def-ad73d2e94bf6.jpg)

The tube holds the unsorted marbles and releases one by one the marbles over the conveyer belt, which moves near the grippe. The gripper then senses the colour due to presence of colour sensors within it and stores in itself where the assigned slot for that colour is. It gives a buzzer sound for end of process.