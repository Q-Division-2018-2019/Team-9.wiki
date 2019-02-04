1. Designers : Sakshi, Sampathkumar, Shrinidhi, Sunil.
1. Clients : Guides.


|Questions such as|Answers for the questions asked|This question helps the designer to|
|-----------------|-------------------------------|-----------------------------------|
|What kind of sorting is expected from the machine?|Sorting of marbles based on colour|objective|          
|How many items do you want to be sorted in a given time?|It should sort 5-6 marbles per minute|objective|
|What features other than this do you expect?||
|Should the machine be portable or fixed at a particular point?|It should be portable|objective|
|How many colors should it sort?|It should sort at least 5 colours|constraint|
|What must be the weight of the marble to be sorted?|It should not be more than 5 gms|contraint|
|How much time should the machine work for better efficiency?||
|What should be the weight of the machine?||
|What is the budget of your machine?||
|Do you want an alert signal at the end of the sorting?|Establish functions|
|Do you want the cargo to be sorted continuously or after the previous item been sorted?||
|Do you want the machine to work continuously?||
|Do you want the machine to sort as fast as possible?|| 
|Do you want the machine to pick and place the cargo by itself?|| 

***

## From the basic survey and interaction with customer

|Observation and from Lit.Survey|Requirements|
|-------------------------------|------------|
|Based on the cost of other sorting machines|Cost of the machine is around Rs.2500-Rs.3000|
|Based on the weight of other sorting machines|Weight of the machine is around 1kg|
|Comparing dimensions of other sorting machine|Dimensions of the machine is `40*30*25` c.cm [LBH]|

***

## List of design objectives 

 1.  Machine must be highly efficient.
1.   Machine should sort the color as fast as possible.
1.   Machine must sort multicolour.
1.   Machine must be portable.
1.   Machine should be eco-friendly.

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