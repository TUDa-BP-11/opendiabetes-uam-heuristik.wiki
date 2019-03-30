# Table of contents
* [Basic idea](#Basic-idea)
* [Our Algorithms](#Our-Algorithms)
  * [PolyCurveFitterAlgo](#PolyCurveFitterAlgo)
  * [QRAlgo](#QRAlgo)
  * [Levenberg-Marquardt-Algorithm](#Levenberg-Marquardt-Algorithm)


# Basic idea
Our basic idea relies on a simple assumption. Using all known insulin and meal events, as well as glucose measurements, it is possible to predict the next glucose measurments reasonably accurately. When comparing the incoming values to the predicted ones, there will most likely be some deviations. Our assumption is, that any considerable positive deviation is due to a meal. We call this deviation, lacking a better name, "nkbg" for "not known blood glucose". As in the portion of the blood glucose we did not know about in advance.

According to the [Glucodyn](http://perceptus.org/about/glucodyn) ([source code](https://github.com/Perceptus/GlucoDyn)) model we use, any meal generates a quadratic growth of blood glucose during the first half of its absorption time. 
It is possible to determine the initial amount of carbs eaten for a specific absorption time
* [By approximating the nkbg values to a quadratic function. ](#Approximating-the-nkbg-values-to-a-quadratic-function)
* [By using various amounts of meals to approximate the nkbg values.](#Using-various-amounts-of-meals-to-approximate-the-nkbg-values)


### Approximating the nkbg values to a quadratic function
We have two examples for this approach: the [PolyCurveFitterAlgo](#PolyCurveFitterAlgo) and the [QRAlgo](#QRAlgo).

What makes the approximation difficult, is that the deviatons will somewhat fluctuate due to unforeseen influences and measuring inaccuracies. Especially shortly after the meal the blood glucose growth is still very small and the fluctuations make up a significant portion of the nkgb. Only later measurements can bring a more reliable sign of a meal. Therefore a trade-off exists between getting accurate meal estimates and not waiting for more measurements before carrying out the calculations to get an earlier estimate.

Any attempt to approximate the nkbg to a quadratic function should be numerically stable, meaning that it should be resistant to fluctuation. We chose a QR decomposition for solving an overdetermined system of linear equations in our [QRAlgo](#QRAlgo), exactly because it has a high numeric stability. 

This method works reasonably well, if the correct absorption time is given to the algorithm. Sadly, it is not possible to determine the amount of carbs and the absorption time simultainously during the first half of the actual apsorption time, since the function curve of a meal during that timeperiod is only unambiguous for a set absorption time.

It is noteworthy, that it is easier to approximate a slow meal by several fast meals, than the other way around. It can indeed be dangerous to try to approximate a fast meal with a considerably longer absorption time, because the first estimate for the amount of carbs will be way too high. Therefore, if *unannounced* fast meals can't be reliably avoided, it is better to set the absorption time at an accordingly smaller value. Again there is a trade-off, this time between what the fastest meal, that can be safely recognized, is and the time it takes until standard meals are recognized in full.

### Using various amounts of meals to approximate the nkbg values.

In this approach, instead of approximating all nkgb to a single function, we try out diffrent arrangements of meals to fit the curve these would produce to the actually occured values. The solution with the smallest error is then chosen, using the least squares approach. For a systematic search we use the [Levenberg-Marquardt-Algorithm](#Levenberg-Marquardt-Algorithm). We iterate over the number of meals, and calculate the best solution for a given number by using the optimization algorithm. The Levenberg–Marquardt algorithm is a robust algorithm, which means it converges with a high propability, even with poor starting conditions. Since the algorithm enforces descending function values, it can never calculate bigger meals, than the set starting value.

# Our Algorithms

## PolyCurveFitterAlgo

This is a basic solution for approximating the nkbg values to a quadratic function. It uses the exiting java class PolynomialCurveFitter to get the function needed. The amount of carbohydrates in the meal is calculated by simply inserting the first coefficients of the function (=a) in the rearranged equation from the Glycodyn model.  
Amount of Carbs = a*(absorbtion time)<sup>2</sup> *Carbohydrate rate/Insulin sensitivity

## QRAlgo

A prerequisite is that a minimum of 3 blood glucose values exist. Although the numeric stability increases with higher number of measurements. 

The algorithm turns the measurements into a `matrix A` with (t<sup>2</sup>, t , 1) as the rows for time t of each measurement and a `vector b` with the corresponding blood glucose values as entries.

Then it solves the equation R&sdot;z = (Q<sup>T</sup>&sdot;b) with A = QR, using a [QR decomposition](https://en.wikipedia.org/wiki/QR_decomposition).  
The amount of carbohydrates in the meal is calculated with the first entry of z. Simply by inserting it in the rearranged equation from the Glycodyn model.



## Levenberg-Marquardt-Algorithm

A prerequisite is that a minimum of 3 blood glucose values exist.

The implementation tries to find the optimal number of meals by 
iteratively trying out 0 to 15 meals. The meal vector is initialized 
with equally spaced times and a total of 200 carbs, distributed evenly 
on all meals. The amount of carbs, as well as the times of the meals will be adjusted during the iterations.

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
