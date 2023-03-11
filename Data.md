> ## Driver Dictionary

The _"Driver"_ dictionary, found near the top of the script, is used to quantify each F1 2022 Driver's skill level into 6 main factors, of which there are 4 _driver_ factors and 2 _team_ factors. Each factor contributes differently to _different stages_ of the weekend. For example, simulated Qualifying Sessions will use the averages of Qualifying data taken over the entire year, while Simulated DNFs will use a mix of the _Reliability_ and _Awareness_ factors to determine if a DNF is caused through driver error or technical issues.

It is also important to note that the Rating Number itself is arbitrary, whether it's 83 or 0.83 - the only thing with real meaning is the gap between each individual driver. As long as the gap stays the same percentage, that's all that matters. The Rating Scale (95 - 65) is just an easier way for us humans to quantify the driver itself.

Each factor has its own Formula, of which can be used to calculate the _individual_ driver scores, of which are typically rated on other internal factors. These factors are listed below:

***

## Driver factors

### **Qualifying**
_100 - ((AQP * 1.8) + ((H2H / 10) * 0.2))_

This calculates 2 weighted factors, Average Qualifying Position (AQP) and Number of times Outqualified by Teammate (H2H).

### **Racecraft**
_100 - ((AFP * 1.8) + (P2C / 10) * 0.2)))_

This calculates 2 weighted factors, Average Finishing Position (AFP) and Points to Champion (P2C).

### **Awareness**
_100 - ((PP * 2.2) + (DED * 2)))_

This calculates 2 weighted factors, Penalty Points at end of Season (PP) and Driver Errors resulting in DNFs (DED).

### Experience

***

## Team factors

### Reliability

### Strategy


***

## Scaling

It should also be noted that each rating is scaled after the Formula is applied to ensure that the scale of the numbers is always (95 - 65).

### Formula
_scaled_rating = 65 + ((rating - min_scale) / (max_scale - min_scale)) * 30_

This formula takes the original ratings, converts them into a decimal and scales them up accordingly to fit the (95 - 65) scale 