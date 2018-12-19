Stuff we might try, in no particular order

* support fashion MNIST
* support CIFAR 10/100
* try using the same weights for every neuron
* try different degrees of the polynomial
    * try to mathematically argue why degree x might be good enough (is it possible to say how close Taylor expansion gets to a function? That is probably function-specific, right?)
* try Regularization (dropout, L1/L2)
* try different update mechanisms (e.g. 100 steps for the normal weights, 1 for the coefficients)
* plot learned functions
* maybe come up with an entirely different update rule
* store coefficients in data frame during training, to be able to plot development later 

