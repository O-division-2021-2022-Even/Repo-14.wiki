# ASSIGN WEIGHTS TO THE OBJECTIVE
|SL NO|OBJECTIVES|WEIGHTS|
|-----|----------|-------|
|1|Safety|7|
|2|Cost|6|
|3|Defense|5|
|4|Attack|5|



# PUGH CHART FOR THE FFOUR ALTERNATIVES DESIGN SHOWN
|SL NO|OBJECTIVES|WEIGHTS|DESIGN 1|DESIGN 2|DESIGN 3|DESIGN 4|
|-----|----------|-------|--------|--------|--------|--------
|1|Safety|7|-|datum|++|0|
|2|Cost|4|0|datum|-|0|
|3|Defense|5|0|datum|+|--|
|4|Attack|5|+|datum|+|+|
||||-2||20|-5|



# JUSTIFICATION FOR PUGH CHART
|SL NO|Objective|Score Allowcated|Justification|
|-----|---------|----------------|-------------|
|1|Safety|-7|Not very safe due to open rotating blade|
||Cost|0||
||Defence|5|Defence is so good|
||Attack|5|It can grab other bot and bring it closer to its blade|
|2|Safety|Datum|Selected as datum|
||Cost|Datum|Selected as datum|
||Defence|Datum|Selected as datum|
||Attack|Datum|Selected as datum|
|3|Safety|14|Not sharp moving parts|
||Cost|-4|Expensive as too many mechanical parts will be used in its firing system|
||Defence|0|Defence is good as it can dodge opponents attack|
||Attack|10|It can attack on opponent from a distance|
|4|Safety|0||
||Cost|0|
||Defence|-10|
||Attack|5|


# PRODUCT ARCHITECTURE

# FUNCTION CLUSTERING 
|SI.NO|SUB SYSTEM|
|-----|----------|
|1|Movement|
|2|Blade movement|
|3|Arm movement|
|4|Range firing|


# INTERACTING BETWEEN SUBSTEMS
|MOVEMENT|BLADE MOVEMENT|ARM MOVEMENT|RANGE FIRING|
|-----|---------|----------------|-------------|
|SPACIAL|YES|YES|YES|
|DATA|NO|NO|YES|
|MATERIAL||||


|BLADE MOVEMENT|MOVEMENT|ARM MOVEMENT|RANGE FIRING|
|-----|---------|----------------|-------------|
|SPACIAL|YES|NO|NO|
|DATA|NO|NO|NO|
|MATERIAL||||

|ARM MOVEMENT|BLADE MOVEMENT|MOVEMENT|RANGE FIRING|
|-----|---------|----------------|-------------|
|SPACIAL|NO|YES|NO|
|DATA|NO|NO|NO|
|MATERIAL||||

|RANGE FIRING|ARM MOVEMENT|BLADE MOVEMENT|MOVEMENT|
|-----|---------|----------------|-------------|
|SPACIAL|NO|NO|YES|
|DATA|NO|NO|YES|
|MATERIAL||||






