
***
1. Designers : Sakshi, Sampathkumar, Shrinidhi, Sunil.
1. Clients : Guides.


|Questions such as|Answers for the questions asked|This question helps the designer to|
|-----------------|-------------------------------|-----------------------------------|
|What kind of sorting is expected from the machine?|Sorting of marbles based on colour|Objective|          
|How many items do you want to be sorted in a given time?|It should sort 5-6 marbles per minute|Objective|
|Should the machine be portable or fixed at a particular point?|It should be portable|Objective|
|How many colors should it sort?|It should sort at least 5 colours|Constraint|
|What must be the weight of the marble to be sorted?|It should not be more than 5 gms|Constraint|
|What must the size of the marble the machine should sort?|Diameter should not be more than 4cm|Constraint|
|What should be the weight of the machine?|Around 2-3kg|Constraint|
|What should be the dimensions of the machine?|Around 40*25*40 cms [LBH]|constraint|
|What should be the time lap between sorting of 2 consecutive marbles?|Around 5s|Constraint|
|What is the budget of your machine?|Around Rs.2500-Rs.3000|Constraint|
|What age group of people are expected to use this machine?|People above the age group of 3 years|constraint|
|Do you want an alert signal at the end of the sorting?|Yes|Function|
|Do you want the machine to pick and place the marble by itself or you want it to be done manually?|It should pick and place marbles by itself near the colour sensor|Function| 
|Do you want the machine to count the marbles of each colour?|yes|Function|
|Where should the colour sensed marbles be collected?|After sensing, the marble must get collected in particular storage containers assigned|Function|

***

## From the basic survey and interaction with customer

|Observation and from Lit.Survey|Requirements|
|-------------------------------|------------|
|Based on the cost of other sorting machines|Cost of the machine is around Rs.2500-Rs.3000|
|Based on the weight of other sorting machines|Weight of the machine is around 2-3kg|
|Comparing dimensions of other sorting machine|Dimensions of the machine is `40*25*40` c.cm [LBH]|

***

## List of design objectives 

1.   Machine should sort the color as fast as possible.
1.   Machine must sort multicolour.
1.   Machine must be portable.
1.   Machine should be compact.
1.   Machine use must easily accessible.

### 1.2 Prioritize the identified design objectives
Priority among various objectives is set through a technique called Pair-wise Comparison Chart (PCC)



|Objectives|Speed|Multicolour|Portable|Compact|Ease of use|Score|
|----------|-----|-----------|--------|-------|-----------|-----|
|Speed|***|0|1|1|1|3|
|Multicolour|1|***|1|1|1|4|
|Portable|0|0|***|0|0|0|
|Compact|0|0|1|***|0|1|
|Ease of use|0|0|1|1|***|2|

Rank the objectives in order of decreasing value of importance and the list is

1. Multicolor
1. Speed
1. Ease of use
1. Compact
1. Portable
 
Based on the information gathered through interaction with client, initial survey and completing phase phase 1.1 the problem definition is formulated as follows

Problem definition version 1.1

Devise a sorting machine which sorts **multicolour** marbles **as soon as possible**. The machine **use should be easily understood**. It should be a **compact** and **portable machine**.

### 1.3 Identify constraints

 1.  Machine should sort at least 5 colors.
1.   It should sort around 5-6 marbles per minute.
1.   Weight of the machine is around 2-3kg.
1.   Dimensions should be around `40*25*40` c.cms.
1. Marble diameter should be less than 4cm.
1. Marble weight should not be more than 5gms.
  
  
Problem definition version 1.2

Devise a sorting machine which sorts **multicolour** marbles **as soon as possible**. The machine **use should be easily understood**. It should be a **compact** and **portable machine**.The machine should sort around **5-6 marbles per minute** of at least **5 colours**. The weight of the machine is around **2-3kg** with dimensions of around **`40*25*40` c.cms**. The marble to be sorted should not exceed **diameter of 4cm** and **weight of around 5gms**.

### 1.4 Establish functions

 1.  Alert signal at the end of process
1.  Marbles should be picked and placed by machine itself for colour sensing
1. Colour sensed marble should get collected in the assigned container
 1. Machine must count the number of marbles of each colour. 

Problem definition version 1.3

Devise a sorting machine which sorts **multicolour** marbles **as soon as possible**. The machine **use should be easily understood**. It should be a **compact** and **portable machine**.The machine should sort around **5-6 items per minute** of at least **5 colours**. The weight of the machine is around **2-3kg** with dimensions of around **`40*25*40` c.cms**.The marble to be sorted should not exceed **diameter of 4cm** and **weight of around 5gms**.The unsorted marbles are placed in a container near colour sensors which after being sensed gets **collected in assigned container** and provides an **alert signal** at the end of the process.Also **count the number of marbles of each color** that are sorted.