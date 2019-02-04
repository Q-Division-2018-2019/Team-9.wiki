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
|What should be the weight of the machine?|1kg|Constraint|
|What should be the time lap between sorting of 2 consecutive marbles?|Around 5s|Constraint|
|What is the budget of your machine?|Around Rs.2500-Rs.3000|Constraint|
|Do you want an alert signal at the end of the sorting?|Yes|Function|
|Do you want the machine to pick and place the marble by itself or you want it to be done manually?|Manually it should be done|Function| 
|Where should the colour sensed marbles be collected?|After sensing, the marble must get collected in particular storage containers assigned|Function|

***

## From the basic survey and interaction with customer

|Observation and from Lit.Survey|Requirements|
|-------------------------------|------------|
|Based on the cost of other sorting machines|Cost of the machine is around Rs.2500-Rs.3000|
|Based on the weight of other sorting machines|Weight of the machine is around 1kg|
|Comparing dimensions of other sorting machine|Dimensions of the machine is `40*30*25` c.cm [LBH]|

***

## List of design objectives 

1.   Machine should sort the color as fast as possible.
1.   Machine must sort multicolour.
1.   Machine must be portable.

### 1.2 Prioritize the identified design objectives
Priority among various objectives is set through a technique called Pair-wise Comparison Chart (PCC)



|Objectives|Efficiency|Speed|Multicolour|Portable|Eco-friendly|Score|
|----------|----------|-----|-----------|--------|------------|-----|
|Efficiency|***|1|0|1|0|2|
|Speed|0|***|0|1|0|1|
|Multicolour|1|1|***|1|0|3|
|Portable|0|0|0|***|0|0|
|Eco-friendly|1|1|1|1|***|4|

Rank the objectives in order of decreasing value of importance and the list is
1. Eco-friendly
1. Multicolour
1. Efficiency
1. Speed
1. Portable
 
Based on the information gathered through interaction with client, initial survey and completing phase phase 1.1 the problem definition is formulated as follows

Problem definition version 1.1

Devise a sorting machine which is eco-friendly, so that it can sort multicolour cargo with great efficiency and speed with a portable system.

### 1.3 Identify constraints

 1.  Machine should sort at least 5 colors.
1.   It should sort around 5-6 items per minute.
1.   Weight of the machine is around 1kg.
1.   Dimensions should be around `40*30*25` c.cms.
  
  
Problem definition version 1.2

Design a sorting machine which is eco-friendly, so that it can sort multicolour cargo with great efficiency and speed with a portable system. The machine should sort around 5-6 items per minute of at least 5 colours. The weight of the machine is around 1kg with dimensions of around `40*30*25` c.cms.

### 1.4 Establish functions

 1.  Alert signal at the end of process
1.  Time interval between two items sorting
1.   Pick and place the cargo for sensing
1.   Sort as fast as possible

Problem definition version 1.3

Devise a sorting machine which is eco-friendly, so that it can sort multicolour cargo with great efficiency and speed with a portable system. The machine should sort around 5-6 items per minute of at least 5 colours. The weight of the machine is around 1kg with dimensions of around `40*30*25` c.cms. The item should be picked and placed for sensing from unsorted group by pick and place mechanism at a particular time interval to sort items as fast as possible. It should give an alert after the completion of the process.