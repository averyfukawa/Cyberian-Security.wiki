# Point calculation documentation
The CaseGrading script is used to calculate the score when a player tries to close a case. The current way it works is by checking the difficulty of the case then crossreferencing it with a dictionary which stores the amount of allowed errors, then it will check if the amount of errors is less than that or not. This will return a bool if the case failed or if they completed it, this bool will also be used in the actual point calculation.

The point calculation works by asking for the amount of time taken, which is not implemented yet, the amount of errors, the difficulty and the evaluation bool that was provided earlier. It will throw the variables int the calculation: 
> (100/t)*d)/e

Where t is the time in seconds, d is the difficulty and e is the amount of errors. Afterwards the evaluation will be checked if it is true 1 will be added on top of the points.

The current calculation is by far not the final calculation. If we had to keep working on the project that calculation would 100% be changed.