‎![image](https://user-images.githubusercontent.com/91033422/230505272-5972440c-6993-491b-ba02-21dcce52aeb6.png)

***

## Driver Dictionary

The _"Driver"_ dictionary, found near the top of the script, is used to quantify each F1 2022 Driver's skill level into 6 main factors, of which there are 4 _driver_ factors and 2 _team_ factors. Each factor contributes differently to _different stages_ of the weekend. For example, simulated Qualifying Sessions will use the averages of Qualifying data taken over the entire year, while Simulated DNFs will use a mix of the _Reliability_ and _Awareness_ factors to determine if a DNF is caused through driver error or technical issues.

It is also important to note that the Rating Number itself is arbitrary, whether it's 83 or 0.83 - the only thing with real meaning is the gap between each individual driver. As long as the gap stays the same percentage, that's all that matters. The Rating Scale (95 - 65) is just an easier way for us humans to quantify the driver itself.

It should also be noted that each rating is scaled after the Formula is applied to ensure that the scale of the numbers is always (95 - 65). This formula takes the original ratings, converts them into a decimal and scales them up accordingly to fit the (95 - 65) scale.

_scaled_rating = 65 + ((rating - min_scale) / (max_scale - min_scale)) * 30_

Each factor has its own Formula, of which can be used to calculate the _individual_ driver scores, of which are typically rated on other internal factors. These factors are listed below, with the number in the brackets signifying the factor at which the data is multiplied by:

## Driver Factors

### **Qualifying**
_Average Qualifying Position (5) + Number of times Outqualified by Teammate (0.5)_

This calculates 2 weighted factors, Average Qualifying Position (AQP) and Number of times Outqualified by Teammate (H2H).

### **Racecraft**
_(AFP * 5) + ((P2C * 0.05)_

This calculates 2 weighted factors, Average Finishing Position (AFP) and Points to Champion (P2C).

### **Awareness**
_(PP * 3) + (DD * 2)_

This calculates 2 weighted factors, Penalty Points at end of Season (PP) and Driver Errors resulting in DNFs (DD).

### Experience
_(RS)_

This calculates 1 unweighted factor, Career Race Starts to Leader (RS).

***

## Team Factors

### Reliability
_((TD * 2) / (LC * 0.00001))_

This calculates 2 weighted factors, Technical Errors resulting in DNFs (DED) and Total Laps Completed (LC).

### Strategy
_((DPR * 2) + TFP)_

This calculates 2 weighted factors, DHL Pitstop Ranking Points to Leader (DPR) and Fastest Pitstops to Leader (TFP).


