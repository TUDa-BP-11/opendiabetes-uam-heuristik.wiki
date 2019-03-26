* [Basic idea](#Basic-idea)
* [Our solutions](#Our-solutions)  
  * [QRAlgo](#QRAlgo)
  * [Levenberg-Marquardt-Algorithm](#Levenberg-Marquardt-Algorithm)


# Basic idea
Our basic idea relies on a simple assumption. Using all known insulin and meal events, as well as glucose measurements, it is possible to predict the next glucose measurments reasonably accurately. When comparing the incoming values to the predicted ones, there will most likely be some deviations. Our assumption is, that any considerable positive deviation is due to a meal. We call this deviation, lacking a better name, "nkbg" for "not known blood glucose". As in the portion of the blood glucose we did not know about in advance.

According to the [Glucodyn model](http://perceptus.org/about/glucodyn) we use, any meal generates a quadratic growth of blood glucose during the first half of its absorption time. By approximating the nkbg to a quadratic function it is possible to determine the initial amount of carbs eaten.

What makes this more difficult, is that the deviatons will somewhat fluctuate due to unforeseen influences and measuring inaccuracies. Especially shortly after the meal the blood glucose growth is still very small and the fluctuations make up a significant portion of the nkgb. Only later measurements can bring a more reliable sign of a meal. Therefore a trade-off exists between getting accurat meal estimates and not waiting for more measurements before carrying out the calculations to get an earlier estimate.

Any attempt to approximate the nkbg to a quadratic function thus has to be numerically stable. We chose a QR decomposition for solving an overdetermined system of linear equations.

**Additional remarks:**  
The source code of the Glycodyn model is available [here](https://github.com/Perceptus/GlucoDyn).

# Our solutions


## QRAlgo

WIP!


## Levenberg-Marquardt-Algorithm

Preliminaries are that a minimum of 3 blood glucose values exists.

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
