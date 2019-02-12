 ## Problem definition

Devise a sorting machine which sorts **multi-color** marbles **as soon as possible** with a **portable** system.
 The machine should sort around **5-6 items per minute** of at least **5 colors**. The weight of the machine is around **2-3 kg** with dimensions of around **`40*25*40` cubic.cms**.The marble to be sorted should not exceed **diameter of 4 cms** and **weight of around 5 grams**. The unsorted marbles are picked and placed **by robotic arm** which after being sensed gets collected in **assigned container** and provides an **alert signal** at the end of the process.Also **count the number of marbles of each color** that are sorted.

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
|1|Placing|Grippers|Conveyer belt|Fork lift|Hopers|
|2|Sensing|Sensors|Image processing||||
|3|Alert signal|Buzzer|Voice|LED|Message||
|4|Display|Screen|Message|Email|Voice||

