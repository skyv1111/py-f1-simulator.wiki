## Driver Dictionary

The _"Driver"_ dictionary, found near the top of the script, is used to quantify each F1 2022 Driver's skill level into 6 main factors, of which there are 4 _driver_ factors and 2 _team_ factors. Each factor contributes differently to _different stages_ of the weekend. For example, simulated Qualifying Sessions will use the averages of Qualifying data taken over the entire year, while Simulated DNFs will use a mix of the _Reliability_ and _Awareness_ factors to determine if a DNF is caused through driver error or technical issues.

It is also important to note that the Rating Number itself is arbitrary, whether it's 83 or 0.83 - the only thing with real meaning is the gap between each individual driver. As long as the gap stays the same percentage, that's all that matters. The Rating Number (50-100) is just an easier way for us humans to quantify the driver itself.

Each factor has its own Formula, of which can be used to calculate the _individual_ driver scores, of which are typically rated on other internal factors. These factors are listed below, along with the Formula and examples of them in use:



***

1. **Qualifying** - (100 - (AQP * 1.8) + ((10 - H2H) * 0.2)))

This takes calculates 2 weighted factors, Average Qualifying Position (AQP) and Number of times Outqualified by Teammate (H2H) - the formula is complicated but it provides an accurate picture into their average qualifying performance. For example, when you substitute their AQP and H2H into the formula. Max Verstappen (the best Qualifier on the grid, given this formula) is given a score of 97, and Nicholas Latifi (the worst Qualifier on the grid, given this formula) is given a score of 65.

1. Racecraft

1. Awareness

1. Experience

1. Reliability

1. Strategy