# Design 1 
![img_20190215_231231](https://user-images.githubusercontent.com/46931837/52901217-4b00cb00-3226-11e9-9834-96e27524005b.jpg)
* Movement of the machine by seed drill ground wheel
* Adjustment driller is fixed
* Seed storage is funnel and dispence seed by rotating disk 
* Soil is leveled by sliding plates 
# Design 2
![img_20190215_231209](https://user-images.githubusercontent.com/46931837/52876403-24d32080-317d-11e9-847c-5462b4c556e9.jpg)
* Movement of the machine by wheels
* Adjustment plough is fixed 
* Seed storage is metal box and dispence seed by rotating disk 
* Soil is leveled by sand coverer 
# Design 3
![img_20190217_181906 1](https://user-images.githubusercontent.com/46931837/52914776-5a4d4a80-32f2-11e9-87c6-499af3f027ce.jpg)
* Movement of the  machine by wheels.
* Driller is used and it moves in vertical direction.
* Seed is stored in square box and dispence seed by rotating disk.
* soil is leveled by metal plate.
# Design 4
![img_20190217_191834 2](https://user-images.githubusercontent.com/46931837/52914177-5ec23500-32eb-11e9-95a6-0315e7ad655b.jpg)
* Movement of the machine by catapillar track wheel.
* Adjustment which move up-down plough is fixed 
* Soil is leveled by metal sheet 
* Seed storage is box and dispence seed by rotating disk through funel
# WEIGHT ASSIGNED TO PRIORITIZED OBJECTIVES:

### 1. cost efficient 
### 2. Automatic
### 3. Sowing speed
### 4. Sowing efficiently
### 5. Eco friendly and user friendly

# Weightage for the objectives:
|Objectives|Weightage|
|----------|----------|
|Cost efficient|5|
|Automatic|8|
|Sowing speed|7|
|Sowing efficiency|9|
|Eco friendly and user friendly|4|

# PUGH Chart:

|Objectives|Weightage|Design 1|Design 2|Design 3|Design 4|
|----------|----------|--------|---------|----------|----------|
|Cost efficient|5|+1|datum|-1|+1|
|Automatic|8|0|datum|0|0|
|Sowing speed|7|-1|datum|-1|-1|
|Sowing efficiency|9|-1|datum|+2|+2|
|Eco friendly and user friendly|4|+1|datum|+1|+1|
|+ score||+9|0|+22|+27|
|- score||-16|0|-12|-7|
|TOTAL||-7|0|+10|+20|

### The concept selected through PUGH chart is design 4 as it gets highest score.

## Justification of PUGH chart:
|design no|objective|Score given|justification|
|--------|--------|---------|--------|
|1.|cost efficient |+5|less complex design so needs less components|
||Automatic|0|every bot is automatic|
||Sowing speed|-7|design 2 works in 2 row at a time so it will take much time than design 2 |
||Sowing efficiency|+1|it will take less power than design 2 because of less operative components|
||Eco friendly and user friendly|+4|design 1 is less complex than 2 so its easy to operate |
|2.|cost efficient |datum|-|
||Automatic|datum|-|
||Sowing speed|datum|-|
||Sowing efficiency|datum|-|
||Eco friendly and user friendly|datum|-|
|3.|cost efficient |+5|less complex design so needs less components|
||Automatic|0|every bot is automatic|
||Sowing speed|-7|design 2 can sow in two row at a time|
||Sowing efficiency|+18|it has only one driller to digging but in design 2 two digging unit is working so design 3 needs less power|
||Eco friendly and user friendly|+4|design 3 is less complex than 2 so its easy to operate|
|4.|cost efficient |+5|less complex design so needs less components|
||Automatic|0|every bot is automatic|
||Sowing speed|-7|design 2 can sow in two row at a time|
||Sowing efficiency|+18|It is less complex than design 2 so needs less components and less power|
||Eco friendly and user friendly|+4|design 4 is less complex than 2 so its easy to operate|
# Selected design
##  Function tree
![functionaltree](https://user-images.githubusercontent.com/46931837/52875079-71b4f800-3179-11e9-8b82-f512c5a144df.jpg)
###  Function and subfunction 
|Function |subfunction |
|---------|------------|
|1.Digging |Hold plough |
| |Moving plough |
|2.seed sowing |storing seed |
| |picking seed(alternatively)|
| |putting seed |
|3.Covering seed|pushing the soil|
| |leveling the ground |
## Clustring of the system
![img_20190215_230916](https://user-images.githubusercontent.com/46931837/52876227-98286280-317c-11e9-8f1a-d220a1e8532c.jpg)

# Subsystem identified:
### 1. Storing and dispensing unit
### 2. Digging unit
### 3. covering unit
### 4. Mobilising unit
### 5. control unit

# Subsystem interaction details:

### 1. Storing and dispensing unit

||Digging unit|covering unit|Mobilising unit|control unit|chassis|
|-----|-------|--------|--------|-------|---------|
|Material|0|0|0|0|0|
|Energy|0|0|0|0|0|
|Data|0|0|0|0|0|
|Spatial arrangement|1|0|0|0|1|

### 2. Digging unit

||Storing and dispensing unit|covering unit|Mobilising unit|control unit|chassis|
|-----|-------|--------|--------|-------|-------|
|Material|0|0|0|0|0|
|Energy|0|0|0|0|0|
|Data|0|0|0|0|0|
|Spatial arrangement|1|0|0|0|1|

### 3. Covering unit

||Storing and dispensing unit|digging unit|Mobilising unit|control unit|chassis|
|-----|-------|--------|--------|-------|-------|
|Material|0|0|0|0|0|
|Energy|0|0|0|0|0|
|Data|0|0|0|0|0|
|Spatial arrangement|0|0|0|0|1|

covering unit should be placed in the back side of bot so that it can cover the seeds as it moves forward.

### 4. Mobilising unit

||Storing and dispensing unit|digging unit|covering unit|control unit|chassis|
|-----|-------|--------|--------|-------|-------|
|Material|0|0|0|0|0|
|Energy|0|0|0|0|0|
|Data|0|0|0|0|0|
|Spatial arrangement|0|0|0|0|1|

### 5. control unit

||Storing and dispensing unit|digging unit|covering unit|mobilising unit|chassis|
|-----|-------|--------|--------|-------|-------|
|Material|0|0|0|0|0|
|Energy|0|0|0|0|0|
|Data|0|1|0|1|0|
|Spatial arrangement|0|0|0|0|1|

Control unit guides the working of all subfunctions.
# COMPONENT HIERACHEY
![screenshot 2](https://user-images.githubusercontent.com/46931837/54035291-08a42b80-41df-11e9-8dea-b9380a8ccb63.png)



