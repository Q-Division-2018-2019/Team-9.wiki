## Below are the prioritized objectives

1. Multicolor
1. Speed
1. Ease of use
1. Compact
1. Portable

## Weights assigned to prioritized objectives

|Objectives|Weightage|
|----------|---------|
|Multicolor|9|
|Speed|8|
|Ease of use|7|
|Compact|5|
|Portable|4|

## PUGH Chart

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Multicolor|9|+|+|Datum|+|
|Speed|8|+|+|Datum|--|
|Ease of Use|7|++|-|Datum|+|
|Compact|5|+|++|Datum|-|
|Portable|4|-|+|Datum|--|
|+Score||+36|+31|0|+16|
|-Score||-4|-7|0|-38|
|Total||+32|+26|0|-31|


## Justification of Pugh chart

|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|----------|-------------|
|1|Multicolour|+|It can sort multicolors. |
||Speed|+|It requires only rotation of slider time.|
||Ease of use|++|Easily the components working can ne understood as it uses all simple mechanisms.|
||Compact|+|It can be confined to a small area be using small lengths for sliding and the containers in near by area.|
||Portable|-|The hoppers and stepper motor might get distorted while moving the system.|
|2|Multicolour|+|It can sort multicolors.|
||Speed|+|The transfer of marbles and the pushing of tubes need time.|
||Ease of use|-|The components need to be made very precise which is difficult.|
||Compact|++|It requires very less space for storage and the sensing unit.|
||Portable|+|It can be easily moved from one place to another.|
|3|Multicolour|Datum||
||Speed|Datum||
||Ease of use|Datum||
||Compact|Datum||
||Portable|Datum||
|4|Multicolour|+|It can sort multicolors.|
||Speed|--|It takes time for the gear to move down and up.|
||Ease of use|+|The strength of materials and mechanism used are difficult to be understood.|
||Compact|-|The support system and the conveyer belt requires huge space.|
||Portable|--|While moving, the gears dislocation may affect the working of the machine.|

## Selected Design

![](https://user-images.githubusercontent.com/47177845/52853563-f97f1000-3141-11e9-82a6-e70b9730e4fb.jpg)

## Clustering of sub-function and functions in to sub system in glass box/function tree.

![screenshot 7](https://user-images.githubusercontent.com/46946519/52909140-36b1e200-32a9-11e9-93b1-6a746cae9e26.png)

## Identified list of sub systems 

|SI No|Sub System name|
|-----|---------------|
|1|Storing and placing unit|
|2|Sensing unit|
|3|Sorting unit|
|4|Displaying unit|

## System Interaction details table

Interaction details:

Material Interactions:Solids,Liquids,and Gases that flow from one system to  next.

Energy Interactions:Energies that must be transmitted or shielded between subsystems.

Data Interactions:Signals(tactile,acoustic,electrical,visual,etc) that must be processed from one subsystem to the next.

Spatial Interactions:Geometrical dimensions,degrees of freedom,tolerances,and constraints that must be maintained between the subsystems

 ### **Sub System 1**

| |Sub System 2|Sub System 3|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction|0|0|0|
|Data Interaction|0|0|0|
|Material Interaction|1|0|0|
|Spatial Interaction|1|0|0|


Explanation:Sub system 1 and Sub system 2 have material as well as spatial interaction because the stored balls need to be take to the sensing unit for color identification.

### Sub System 2

| |Sub System 1|Sub System 3|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction|0|0|0|
|Data Interaction|0|1|1|
|Material Interaction|1|1|0|
|Spatial Interaction|1|1|0|


Explanation: Sub system 1 and sub system 2 have material and spatial interaction because the marbles in the storing unit need to be transferred to the sensing unit. Sub system 2 and sub system 3 have data, spatial and material interaction because the sorted marbles need to be taken to the sorting unit to place it in the right container according to its identified color. Sub system 2 and sub system 4 have data interaction because the the display unit should count the number of sorted marbles as well as display each sorted marble with its identified color.  


### Sub System 3

| |Sub System 1|Sub System 2|Sub System 4|
|-|------------|------------|------------|
|Energy Interaction|0|0|0|
|Data Interaction|0|1|0|
|Material Interaction|0|1|0|
|Spatial Interaction|0|1|1|


Explanation:  Sub system 2 and sub system 3 have data, spatial and material interaction because the unsorted marbles need to be sensed on the basis of its color.Sub system 3 and sub system 4 have spatial interaction. 

### Sub System 4
| |Sub System 1|Sub System 2|Sub System 3|
|-|------------|------------|------------|
|Energy Interaction|0|0|0|
|Data Interaction|0|1|0|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|1|


Explanation: Sub system 2 and sub system 4 have data interaction because the the display unit should count the number of sorted marbles as well as display each sorted marble with its identified color.Sub system 3 and sub system 4 have spatial interaction. 





## Functional tree vs Component Hierarchy

![](https://user-images.githubusercontent.com/46927928/52909276-467ef580-32ac-11e9-9d0f-9222db3a4f3a.png)
## System Interaction details table