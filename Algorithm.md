The OpenDiabetes-Algo module contains the main class to start reading data and calculating meals. The `de.opendiabetes.vault.main.Main` class takes several different arguments that determine the behaviour of the algorithm. If no arguments are given the program will display help messages for all arguments.

# Table of Contents
* [How our algorithms work](#How-our-algorithms-work)
  * [Basic idea for calculating unannounced meals](#Basic-idea-for-calculating-unannounced-meals)
  * [Our Algorithms](#Our-Algorithms)
    * [PolyCurveFitterAlgo](#PolyCurveFitterAlgo)
    * [QRAlgo](#QRAlgo)
    * [Levenberg-Marquardt-Algorithm](#Levenberg-Marquardt-Algorithm)
* [How to execute an algorithm](#How-to-execute-an-algorithm)
  * [Commandline Usage](#commandline-usage)
    * [Arguments](#arguments)
      * [Data Provider](#data-providers)
      * [Algorithm](#algorithms)
      * [Output](#output)
      * [Options and Tuning](#options-and-tuning)
    * [Examples](#examples)

# How our algorithms work
## Basic idea for calculating unannounced meals
Our basic idea relies on a simple assumption. Using all known insulin and meal events, as well as glucose measurements, it is possible to predict the next glucose measurments reasonably accurately. When comparing the incoming values to the predicted ones, there will most likely be some deviations. Our assumption is, that any considerable positive deviation is due to a meal. We call this deviation, lacking a better name, "nkbg" for "not known blood glucose". As in the portion of the blood glucose we did not know about in advance.

According to the [Glucodyn](http://perceptus.org/about/glucodyn) ([source code](https://github.com/Perceptus/GlucoDyn)) model we use, any meal generates a quadratic growth of blood glucose during the first half of its absorption time. 
It is possible to determine the initial amount of carbs eaten for a specific absorption time
* [By approximating the nkbg values to a quadratic function. ](#Approximating-the-nkbg-values-to-a-quadratic-function)
* [By using various amounts of meals to approximate the nkbg values.](#Using-various-amounts-of-meals-to-approximate-the-nkbg-values)


#### Approximating the nkbg values to a quadratic function
We have two examples for this approach: the [PolyCurveFitterAlgo](#PolyCurveFitterAlgo) and the [QRAlgo](#QRAlgo).

What makes the approximation difficult, is that the deviatons will somewhat fluctuate due to unforeseen influences and measuring inaccuracies. Especially shortly after the meal the blood glucose growth is still very small and the fluctuations make up a significant portion of the nkgb. Only later measurements can bring a more reliable sign of a meal. Therefore a trade-off exists between getting accurate meal estimates and not waiting for more measurements before carrying out the calculations to get an earlier estimate.

Any attempt to approximate the nkbg to a quadratic function should be numerically stable, meaning that it should be resistant to fluctuation. We chose a QR decomposition for solving an overdetermined system of linear equations in our [QRAlgo](#QRAlgo), exactly because it has a high numeric stability. 

This method works reasonably well, if the correct absorption time is given to the algorithm. Sadly, it is not possible to determine the amount of carbs and the absorption time simultainously during the first half of the actual apsorption time, since the function curve of a meal during that timeperiod is only unambiguous for a set absorption time.

It is noteworthy, that it is easier to approximate a slow meal by several fast meals, than the other way around. It can indeed be dangerous to try to approximate a fast meal with a considerably longer absorption time, because the first estimate for the amount of carbs will be way too high. Therefore, if *unannounced* fast meals can't be reliably avoided, it is better to set the absorption time at an accordingly smaller value. Again there is a trade-off, this time between what the fastest meal, that can be safely recognized, is and the time it takes until standard meals are recognized in full.

#### Using various amounts of meals to approximate the nkbg values.

In this approach, instead of approximating all nkgb to a single function, we try out diffrent arrangements of meals to fit the curve these would produce to the actually occured values. The solution with the smallest error is then chosen, using the least squares approach. For a systematic search we use the [Levenberg-Marquardt-Algorithm](#Levenberg-Marquardt-Algorithm). We iterate over the number of meals, and calculate the best solution for a given number by using the optimization algorithm. The Levenberg–Marquardt algorithm is a robust algorithm, which means it converges with a high propability, even with poor starting conditions. Since the algorithm enforces descending function values, it can never calculate bigger meals, than the set starting value.

## Our Algorithms

### PolyCurveFitterAlgo

This is a basic solution for approximating the nkbg values to a quadratic function. It uses the exiting java class PolynomialCurveFitter to get the function needed. The amount of carbohydrates in the meal is calculated by simply inserting the first coefficients of the function (=a) in the rearranged equation from the Glycodyn model.  
Amount of Carbs = a*(absorbtion time)<sup>2</sup> *Carbohydrate rate/Insulin sensitivity

### QRAlgo

A prerequisite is that a minimum of 3 blood glucose values exist. Although the numeric stability increases with higher number of measurements. 

The algorithm turns the measurements into a `matrix A` with (t<sup>2</sup>, t , 1) as the rows for time t of each measurement and a `vector b` with the corresponding blood glucose values as entries.

Then it solves the equation R&sdot;z = (Q<sup>T</sup>&sdot;b) with A = QR, using a [QR decomposition](https://en.wikipedia.org/wiki/QR_decomposition).  
The amount of carbohydrates in the meal is calculated with the first entry of z. Simply by inserting it in the rearranged equation from the Glycodyn model.

### Levenberg-Marquardt-Algorithm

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

# How to execute an algorithm
## Commandline Usage
### Arguments
#### Data Providers
Data providers represent the different possibilities to pass data to the algorithm. They can take different additional required arguments.

##### DataProvider
| Short | Long | Type | Required |
|-|-|-|-|
| `-p` | `--dataprovider` | Option | *true* |

Sets the dataprovider used. Possible arguments: `nightscout` and `file`.

##### Host
| Short | Long | Type | Required |
|-|-|-|-|
| `-h` | `--host` | Option | *true* |

Use with the `nightscout` dataprovider. Specifies your Nightscout server location with protocol and port: `https://mydomain.tld:1234`

##### API secret
| Short | Long | Type | Required |
|-|-|-|-|
| `-s` | `--secret` | Option | *false* |

Use with the `nightscout` dataprovider. Specifies your Nightscout API secret.

##### Entries File
| Short | Long | Type | Required |
|-|-|-|-|
| `-E` | `--entries` | Option | *true* |

Use with the `file` dataprovider. Specifies the path to a JSON file containing all cgm values.

##### Treatments File
| Short | Long | Type | Required |
|-|-|-|-|
| `-T` | `--treatments` | Option | *true* |

Use with the `file` dataprovider. Specifies the path to a JSON file containing all treatments.

##### Profile File
| Short | Long | Type | Required |
|-|-|-|-|
| `-P` | `--profile` | Option | *true* |

Use with the `file` dataprovider. Specifies the path to a JSON file containing the nightscout profile.

#### Algorithms
##### Algorithm
| Short | Long | Type | Default |
|-|-|-|-|
| `-a` | `--algorithm` | Option | `lm` |

Sets the algorithm used. Possible arguments: 
* `lm` for the [Levenberg-Marquardt-Algorithm](#Levenberg-Marquardt-Algorithm)
* `qr` for the [QRAlgo](#QRAlgo)
* `poly` for the [PolyCurveFitterAlgo](#PolyCurveFitterAlgo)

##### Absorption Time
| Short | Long | Type | Default |
|-|-|-|-|
| `-t` | `--absorption-time` | Option | `120` |

Time to absorb a meal in minutes

##### Insulin Duration
| Short | Long | Type | Default |
|-|-|-|-|
| `-i` | `--insulin-duration` | Option | `180` |

Duration of used insulin in minutes

##### Peak
| Short | Long | Type | Default |
|-|-|-|-|
| | `--peak` | Option | `55` |

Duration in minutes until insulin action reaches it’s peak activity level

#### Output
##### Target Host
| Short | Long | Type | Required |
|-|-|-|-|
| `-H` | `--target-host` | Option | *false* |

URL of the Nightscout server that you want to calculated upload meals to. Make sure to include the protocol and port.

##### Target Secret
| Short | Long | Type | Required |
|-|-|-|-|
| `-S` | `--target-secret` | Option | *false* |

API secret of the target Nightscout server.

##### File
| Short | Long | Type | Required |
|-|-|-|-|
| `-o` | `--output-file` | Option | *false* |

Path to file where the meals should be saved in.

##### Plot
| Short | Long | Type | Required |
|-|-|-|-|
| | `--plot` | Option | *false* |

Plot meals, blood glucose and predicted values with pythons matplotlib. Make sure to have python and matplotlib installed.

#### Options and Tuning
##### Overwrite File
| Short | Long | Type | Default |
|-|-|-|-|
| | `--overwrite` | Switch | `false` |

Overwrite existing files when using the [File](#file) option.

##### Upload All Data
| Short | Long | Type | Default |
|-|-|-|-|
| | `--upload-all` | Switch | `false` |

Use with the [Target Host](#target-host) option. Upload all used meals, bg-values, bolus and basal treatments.

##### Batch Size
| Short | Long | Type | Default |
|-|-|-|-|
| | `--batch-size` | Option | `100` |

Defines how many entries should be downloaded or uploaded at once when sending GET or POST requests to a Nightscout server.

##### Latest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--latest` | Option | current date and time |

The latest point in time to load data for calculations. ISO-8601 formatted date and time.

##### Oldest
| Short | Long | Type | Default |
|-|-|-|-|
| | `--oldest` | Option | `1970-01-01T00:00:00.000Z` |

The oldest point in time to load data for calculations. ISO-8601 formatted date and time.

### Examples
In the following examples replace `Algo.jar` with the actual name of your jar file.

    java -jar Algo.jar

Prints an argument explanation and a list of available data providers and algorithms.

    java -jar Algo.jar -p nightscout -h https://mynightscouthost.com:1234 -s mysecret -a lm

Reads data from the given Nightscout instance and passes it to the Levenberg-Marquardt algorithm.

    java -jar Algo.jar -p file -E entries.json -T treatments.json -P profile.json -a poly

Reads data from the given files and passes it to the PolyCurveFitter algorithm.

    java -jar Algo.jar -p nightscout -h https://mynightscouthost.com:1234 -s mysecret -H https://myothernightscouthost.com:1337 -S myothersecret --plot

Reads data from the given Nightscout instance and passes it to the default algorithm. Takes calculated meals and uploads them to another Nightscout instance and opens a plot displaying the calculations.
