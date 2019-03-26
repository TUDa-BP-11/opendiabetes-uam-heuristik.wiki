# Basic idea
Our basic idea relies on a simple assumption. Using all known insulin and meal event, as well as glucose measurements, it is possible to predict the next few glucose measurments reasonable accurately. When comparing the incoming values to the predicted ones, there will most likely be some deviations. Our assumption is, that any considerable positive deviation is due to a meal. We call this deviation lacking a better name "nkbg" for "not known blood glucose". As in the blood glucose part we did not know about in advance.

According to the glucodyn model we use, any meal generates a quadratic growth of blood glucose during the first half of the absorption time. By approximating the nkbg to a quadratic function it is possible to determine the initial amount of carbs eaten.





additional remarks:
we use the [Glycodyn modell](http://perceptus.org/about/glucodyn) for the predictions. Source Code available [here](https://github.com/Perceptus/GlucoDyn).
# Our Solutions



## Levenberg-Marquardt-Algorithm


In preparation, the algorithm iterates over all entries of the known 
blood glucose values and substracts the predicted blood 
glucose values based on insulin data. The result is called "not known 
blood glucose" nkbg

Preliminaries are that a minimum of 3 blood glucose values exists.

The nkbg is due to an unknown amount of carbohydrates, ingested 
at unknown times, called meals. The LM-Algo estimates all meals 
simultaneously. 

The implementation tries to find the optimal number of meals by 
iteratively trying out 0 to 15 meals. The meal vector is initialized 
with equally spaced times and a total of 200 carbs, distributed evenly 
on all meals. 

For each number of meals, up to 10000 LM-iterations are performed. 
[Except for zero meals, which is calculated as base truth.]
The Jacobian matrix and error vector are calculated based on nkbg and 
the current mealTimes and mealValues vectors. The Jacobian contains for 
all BG times and all meals the derivatives in direction of mealValue 
and mealTime.

The iteration step delta is calculated as 

![delta = (J'J + mu I)^{-1} J' e](https://latex.codecogs.com/gif.latex?\boldsymbol{\delta}&space;=&space;(\bold{J}^T&space;\bold{J}&space;&plus;&space;\mu&space;\bold{I})^{-1}&space;\bold{J}^T\bold{e})

where µ is calculated according to current error norm

![µ = µ0 |e|^2](https://latex.codecogs.com/gif.latex?\mu&space;=&space;\mu_0&space;|\bold{e}|^2)

[![(J'J + µI)^{-1}](https://latex.codecogs.com/gif.latex?(\bold{J}^T&space;\bold{J}&space;&plus;&space;\mu&space;\bold{I})^{-1}) is calculated using singular value decomposition.]

mealTimes and mealValues are updated by adding the corresponding parts 
of delta. Afterwards, mealValues and mealTimes are restricted to 
boundary conditions (i.e. mealValues >= 0, mealTimes within time frame)

The break conditions are: 
1) relative error, i.e. all elements of error vector 
divided by corresponding bg values less than 10%
breaks complete search, last result is returned. 
2) error norm changes by less than 1e-7 after at least 10 iterations
breaks inner loop and continues with increased number of meals
3) delta contains any NaN or infinite values due to numerical issues
breaks inner loop and continues with increased number of meals

Finally, all meals at the same minute are summed up. If any meal is estimated 
exactly at firstTime-absorbtionTime, it is not returned but replaced by 
a startValue-offset in CGMPlotter.

The time frame contains one absorption time before first bg value (to estimate 
constant offset) until time of last bg value.


